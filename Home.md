# ControllerMachine

Ponte entre um sistema (ERP, PDV, o que for) e a rede local da loja
(impressoras comuns, impressora fiscal/NFC-e, balanças) — contorna CGNAT
sem esse sistema precisar estar na mesma rede do cliente.

Projeto **open source (GPLv3)**. A Thenorian usa isso embutido no **Simple
ERP** — é a implementação de referência citada nos exemplos desta página
— mas nada aqui depende dele: qualquer sistema pode embutir a mesma ponte
pro próprio caso (ver "Como embutir" mais abaixo).

## Princípio de arquitetura

> O Controller Machine é **apenas a ponte**. Ele não guarda regra de
> negócio nem decide layout de nota fiscal por conta própria — isso é
> sempre de quem embutiu o `server/`. A ponte não precisa ser uma nave
> espacial, ela tem que ser uma ponte.

Dois componentes, nada mais:

```mermaid
flowchart LR
    subgraph ERP["Processo de quem integra (ex.: Simple ERP)"]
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

- **`server/`** — não é um servidor separado. É código que **quem for
  integrar copia pro próprio processo** e roda numa thread própria
  (`ControllerConnector`, e a fachada `Server` em volta dele).
- **`client/`** — o Controller Machine em si, roda na loja. Windows:
  ícone na bandeja + janela de cadastro. Linux: serviço systemd.

Consequência prática dessa regra: qualquer coisa que seja **decisão de
negócio** (layout de nota fiscal, regra fiscal, texto padrão) mora do
lado de quem integrou e chega ao Controller Machine por *push* — nunca
por edição manual em cada máquina cliente.

## Como embutir no seu sistema

1. Copie a pasta `server/` inteira pro seu repositório (`connector.py` +
   `templates.py` + `server.py` — só biblioteca padrão do Python).
2. Escreva `check_auth(controller_id, secret) -> bool` consultando o seu
   próprio banco — nem `ControllerConnector` nem `Server` guardam nada
   sobre empresas/licenças de quem os usa.
3. `Server(auth_check=check_auth).start()` numa thread própria (não
   bloqueia). Ver a tabela de métodos mais abaixo.

Detalhes e o passo a passo completo estão em `server/README.md`.

## Modelo de impressão (DANFE NFC-e / Cupom) é sincronizado, não editado local

O layout do cupom/nota já foi um editor de GUI local — cada Controller
Machine guardava seu próprio `template` em `config.json`, editado à mão.
Isso significava: toda vez que uma regra fiscal ou o leiaute mudava, era
preciso abrir a janela em cada computador de cada cliente, um por um.

Isso foi invertido: agora quem embutiu o `server/` é a fonte de verdade
do layout, e empurra o `template` pra cada Controller Machine por um job
na conexão que já existe (mesmo socket usado pra imprimir e atualizar
balança) — o client só recebe, cacheia em `config.json` (pra continuar
imprimindo se a conexão cair) e renderiza. Não existe GUI de edição de
layout do lado do client, de propósito.

### Do lado do Controller Machine (`client/`)

- `devices/printer_fiscal.py::render_danfe_nfce(payload, template=...)` —
  desenha o ESC/POS. `payload` é dado da venda (nunca layout); `template`
  é o que foi empurrado por último.
- `devices/template_text.py` — expande os placeholders `{{campo}}` e a
  repetição `{"x"*N}` dentro de `header_text`/`footer_text`/`mensagem_empresa`
  (nunca `eval()` de verdade, só regex restrito — ver
  `printer_fiscal.py::_contexto_template` pra lista de campos disponíveis:
  razão social, CNPJ/CPF, IE, endereço, atendente, pdv_label, número,
  série, chave de acesso, protocolo, valores...).
- `catalog.py::DeviceCatalog.set_device_template(device_id, template)` —
  aplica um template recebido, nunca chamado a partir de edição local.
- `main.py::handle_job` — trata o job `kind == "set_template"` chegando
  do connector e chama `set_device_template`.

### Do lado de quem integrou (`server/`)

`server/connector.py::ControllerConnector` continua sendo **só
transporte** (socket, job, ack) — não sabe nada de layout. Quem sabe é
`server/templates.py` + `server/server.py`:

```python
from server.server import Server
from server.templates import NFCe, Text, QRCode

server = Server(auth_check=check_auth)
server.start()

# 1. cria já com os valores prontos (estilo Tkinter) ou ajusta atributo depois
server.template.NFCe = NFCe(
    header=Text(text="Loja Centro — Rua das Flores, 123"),
    footer=Text(text="Volte sempre!"),
    mensagem_empresa=Text(text="Siga @lojacentro"),
    qr_code=QRCode(size=8),
    mostrar_ie=False,
    pdv_label="Caixa 1",       # nunca o nome do dispositivo de impressão
    fonte_pequena=True,        # Font B (ESC/POS) — condensada
)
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

`Template` (base) → `NFCe`, `NFe`, `Cupom` (por herança). `Text` e
`QRCode` são componentes reutilizáveis (`Text(text=..., bold=..., align=...)`,
`QRCode(size=..., error_correction=...)`) — de propósito sem `fontsize`
(impressora térmica ESC/POS não tem fonte variável por trecho, só o
toggle `fonte_pequena` pro documento inteiro) e sem `value` no QR (o
conteúdo vem da VENDA, nunca do template). `.to_dict()` serializa pro
mesmo dict que `render_danfe_nfce` já espera — nada muda no client por
causa disso.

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

`auth_check(controller_id, secret) -> bool` é sempre implementado por quem
integra — nem `ControllerConnector` nem `Server` guardam nada sobre
empresas/licenças.

## Outros documentos, não fiscais

- **Cupom de caixa** (`devices/printer_cash.py::render_cupom_caixa`) —
  comprovante interno de abertura/fechamento de caixa, nunca passa pela
  SEFAZ nem usa o layout/vocabulário da NFC-e. Despachado no mesmo canal
  fiscal (`kind="print_fiscal_nfce"`), identificado por
  `tipo_documento="caixa"` no payload.
- **Histórico de impressão** (`print_history.py`, aba "Histórico" na
  janela) — registro local (SQLite) de cada job executado, sucesso/falha,
  nunca o conteúdo impresso.

## Mapa do repositório

```
client/                       # roda na loja
  catalog.py                  # catálogo local, IDs imutáveis
  config.py                   # config.json (schema Windows/Linux igual)
  discovery.py                # impressoras já instaladas no SO
  transport.py                # socket com o Server, reconexão
  print_history.py            # histórico local de impressão (SQLite)
  devices/
    printer_fiscal.py         # DANFE NFC-e / cupom (render_danfe_nfce)
    printer_cash.py           # cupom de abertura/fechamento de caixa
    template_text.py          # motor de placeholder {{campo}} / {"x"*N}
    escpos.py                 # builder ESC/POS (Font A/B, ASCII, corte...)
    scale/                    # formatter por marca de balança
  gui/
    window.py                 # janela Tkinter (abas Geral/Dispositivos/Histórico/Log)

server/                       # copiado pro processo de quem integra
  connector.py                # ControllerConnector — só transporte
  templates.py                # Template / NFCe / NFe / Cupom (OOP)
  server.py                   # Server — fachada (connector + template)
  example_usage.py            # demo sem precisar de nenhum sistema real
```

Documentação técnica adicional (protocolo, schema completo de
`config.json`, regra de IDs) no vault do Obsidian da Thenorian, handoff
"Controller Machine" — documentação **interna** da Thenorian, não é
necessária pra usar ou contribuir com este repositório.
