# Setup — Baton

## Requisitos

- Computador com Python 3 (macOS: Xcode Command Line Tools para o `swiftc`; Windows: Python do python.org com Tk; Linux: `xdotool`, e `python3-gi` com Gtk 3 para a camada).
- Celular (iPhone ou Android) e computador na mesma tailnet (Tailscale).
- Permissões do macOS: Acessibilidade (teclas e mouse) e Gravação de Tela, se solicitado.

## Uso

```bash
git clone https://github.com/pedroiff0/baton
cd baton
python3 baton.py                      # modo externo
python3 baton.py slides.pdf           # modo tela, com slides.notas.md opcional
python3 baton.py --instalar           # inicia no login (launchd)
```

Ler o QR code exibido no terminal com o iPhone e adicionar o site à tela de início.

## Testes

```bash
python3 -m unittest tests/test_baton.py
```

Configuração fica em `~/.config/baton` e cache do pdf.js em `~/.cache/baton`. O projeto não usa chaves nem serviços externos além do Tailscale; por isso não há `KEYS.md`.
