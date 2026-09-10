# ControllerMachine

Ponte entre o Simple ERP e a rede local da loja (impressoras comuns,
impressora fiscal/NFC-e, balanças) — contorna CGNAT sem o Simple ERP
precisar estar na mesma rede do cliente.

## Princípio de arquitetura

> O Controller Machine é **apenas a ponte**. Ele não guarda regra de
> negócio nem decide layout de nota fiscal por conta própria — isso é
> sempre do Simple ERP. A ponte não precisa ser uma nave espacial, ela
> tem que ser uma ponte.

Dois componentes, nada mais:

```mermaid
flowchart LR
    subgraph ERP["Processo do Simple ERP"]
        LOGIC["Resto do sistema (telas, PDV...)"]
        SRV["Server / ControllerConnector<br/>(thread própria)"]
        LOGIC -- "chamada de função Python" --> SRV
    end
    SRV -- "socket TCP persistente<br/>(iniciado pelo Controller)" --> CTRL
    subgraph CTRL["Controller Machine (na loja)"]
        DEV1["Impressora comum"]
        DEV2["Impressora fiscal (DANFE)"]
        DEV3["Balança"]
    end
```

- **`server/`** — não é um servidor separado. É código que o **Simple
  ERP copia pro próprio processo** e roda numa thread própria
  (`ControllerConnector`, e a fachada `Server` em volta dele).
- **`client/`** — o Controller Machine em si, roda na loja. Windows:
  ícone na bandeja + janela de cadastro. Linux: serviço systemd.

Consequência prática dessa regra: qualquer coisa que seja **decisão de
negócio** (layout de nota fiscal, regra fiscal, texto padrão) mora no
Simple ERP e chega ao Controller Machine por *push* — nunca por edição
manual em cada máquina cliente.

## Modelo de impressão (DANFE NFC-e / Cupom) é sincronizado, não editado local

Até setembro/2026 o layout do cupom/nota era um editor de GUI local
(`gui/template_editor.py`) — cada Controller Machine guardava seu próprio
`template` em `config.json`, editado à mão. Isso significava: toda vez
que uma regra fiscal ou o leiaute mudava, era preciso abrir a janela em
cada computador de cada cliente, um por um.

Isso foi invertido: agora o **Simple ERP é a fonte de verdade do
layout**, e empurra o `template` pra cada Controller Machine por um job
na conexão que já existe (mesmo socket usado pra imprimir e atualizar
balança) — o client só recebe, cacheia em `config.json` (pra continuar
imprimindo se a conexão cair) e renderiza. A GUI local virou **só
leitura** (mostra o que está em cache, não deixa editar).

### Do lado do Controller Machine (`client/`)

- `devices/printer_fiscal.py::render_danfe_nfce(payload, template=...)` —
  desenha o ESC/POS. `payload` é dado da venda (nunca layout); `template`
  é o que o Simple ERP mandou por último.
- `catalog.py::DeviceCatalog.set_device_template(device_id, template)` —
  aplica um template recebido, nunca chamado a partir de edição local.
- `main.py::handle_job` — trata o job `kind == "set_template"` chegando
  do connector e chama `set_device_template`.
- `gui/template_editor.py::TemplateStatusFrame` — painel só leitura no
  formulário de dispositivo, mostra o template em cache.

### Do lado do Simple ERP (`server/`)

`server/connector.py::ControllerConnector` continua sendo **só
transporte** (socket, job, ack) — não sabe nada de layout. Quem sabe é
`server/templates.py` + `server/server.py`, pensados pra rodar dentro do
Simple ERP:

```python
from server.server import Server

server = Server(auth_check=check_auth)
server.start()

# 1. ajustar atributo direto
server.template.NFCe.cabecalho.mostrar_ie = False
server.template.NFCe.qr_code.module_size = 8
server.template.NFCe.mensagem_empresa.texto_padrao = "Volte sempre!"

# manda pra um dispositivo específico
server.push_template(controller_id, device_id, "NFCe")
```

```python
# 2. quando não é só um valor, é a própria regra de montagem que muda —
# herda e sobrescreve
from server.templates import NFCe

class MinhaNFCe(NFCe):
    def to_dict(self):
        d = super().to_dict()
        d["mensagem_empresa"] = d["mensagem_empresa"].upper()
        return d

server.template.NFCe = MinhaNFCe()
```

```python
# 3. propagar pra empresa inteira quando uma regra fiscal mudar —
# nunca ida loja por loja
for controller_id in controllers_da_empresa(empresa_id):
    for device_id, info in server.list_devices(controller_id).items():
        if info["type"] == "printer_fiscal":
            server.push_template(controller_id, device_id, "NFCe")
```

`Template` (base) → `NFCe`, `NFe`, `Cupom` (por herança). Cada um tem
seções como objetos: `.cabecalho`, `.qr_code`, `.rodape`,
`.mensagem_empresa`. `.to_dict()` serializa pro mesmo dict que
`render_danfe_nfce` já espera — nada mudou no client por causa disso.

`Cupom` é o único tipo com `blocos_customizados` (Modo Avançado — troca o
documento padrão inteiro por uma lista de blocos). NFC-e/NFe nunca leem
essa chave — a trava é estrutural em `render_danfe_nfce`, não depende de
nenhuma validação externa.

### O que NÃO é resolvido por isso

Se um dia a regra fiscal exigir algo que o **renderer não sabe desenhar**
(ex.: dois QR Codes onde hoje só existe um campo `qrcode_url`), isso não
é mais "mudar o template" — é uma capacidade nova de código, que precisa
de deploy no Controller Machine. Não existe hoje um mecanismo de
auto-update pro código do client (só pra config/template via push) — é o
próximo problema desta mesma classe, se aparecer.

## API do `Server` / `ControllerConnector`

| Método | O que faz |
|---|---|
| `is_online(controller_id, device_id=None)` | Loja (ou dispositivo) está conectada agora? |
| `list_devices(controller_id)` | Catálogo anunciado pela última vez |
| `send_print_job(controller_id, device_id, data_type, data_base64)` | Impressão comum |
| `send_fiscal_job(controller_id, device_id, payload)` | Imprime DANFE-NFCe/cupom |
| `send_scale_update(controller_id, device_id, produtos)` | Atualiza tabela da balança |
| `send_template_update(controller_id, device_id, template)` / `Server.push_template(..., "NFCe")` | Empurra o layout — ver seção acima |

`auth_check(controller_id, secret) -> bool` é sempre implementado pelo
Simple ERP — nem `ControllerConnector` nem `Server` guardam nada sobre
empresas/licenças.

## Mapa do repositório

```
client/                       # roda na loja
  catalog.py                  # catálogo local, IDs imutáveis
  config.py                   # config.json (schema Windows/Linux igual)
  discovery.py                # impressoras já instaladas no SO
  transport.py                # socket com o Server, reconexão
  devices/
    printer_fiscal.py         # DANFE NFC-e / cupom (render_danfe_nfce)
    scale/                    # formatter por marca de balança
  gui/
    window.py                 # janela Tkinter (Windows)
    template_editor.py        # status (só leitura) do template

server/                       # copiado pro processo do Simple ERP
  connector.py                # ControllerConnector — só transporte
  templates.py                # Template / NFCe / NFe / Cupom (OOP)
  server.py                   # Server — fachada (connector + template)
  example_usage.py            # demo sem precisar do Simple ERP de verdade
```

Documentação técnica adicional (protocolo, schema completo de
`config.json`, regra de IDs) no vault do Obsidian da Thenorian, handoff
"Controller Machine".
