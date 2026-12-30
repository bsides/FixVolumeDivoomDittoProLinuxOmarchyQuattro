# Corrigir Volume da Divoom Ditoo Pro (USB) no Omarchy

## Causa
O chip USB informa uma curva de decibéis (dB) incorreta para o ALSA/PipeWire, fazendo o mixer de hardware cortar o som abaixo de 55%.

## Solução (WirePlumber Soft-Mixer)

### 1. Identificar o `device.name`
Com a caixa conectada via USB, liste os dispositivos e inspecione o ID da Divoom:

```bash
wpctl status
wpctl inspect <ID> | grep device.name
```

### 2. Configurar a regra no WirePlumber
Crie o diretório e o arquivo `~/.config/wireplumber/wireplumber.conf.d/50-divoom-volume.conf`:

```bash
mkdir -p ~/.config/wireplumber/wireplumber.conf.d
nano ~/.config/wireplumber/wireplumber.conf.d/50-divoom-volume.conf
```

Conteúdo do arquivo (substitua pelo `device.name` encontrado no passo 1):

```json
monitor.alsa.rules = [
  {
    matches = [
      {
        device.name = "alsa_card.usb-COLOQUE_O_NOME_AQUI"
      }
    ]
    actions = {
      update-props = {
        api.alsa.soft-mixer = true
        api.alsa.ignore-dB = true
      }
    }
  }
]
```

### 3. Aplicar e fixar o volume base
1. Reinicie os serviços de áudio:
   ```bash
   systemctl --user restart pipewire pipewire-pulse wireplumber
   ```
2. Abra o `alsamixer` no terminal, aperte `F6`, selecione a Divoom Ditoo Pro e deixe o volume interno em **100%**.
3. Saia com `Esc` e salve o estado do ALSA:
   ```bash
   sudo alsactl store
   ```

