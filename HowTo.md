# Alistar 
## Instalar py Virtual Env

```bash
sudo apt install -y python3-venv python3-full
python3 -m venv ~/venv-esptool
source ~/venv-esptool/bin/activate
pip install --upgrade pip
pip install esptool pyserial
# cuando quieras salir:  deactivate
```

## Probar
```bash
esptool.py --help
```


## Flashear
```bash
source ~/venv-esptool/bin/activate
# buscar puerto
dmesg | grep -i tty
esptool.py --port /dev/ttyUSB0 --baud 460800 erase_flash
```



## .bin unico

```bash
esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash \
  --flash_mode dio --flash_freq 40m --flash_size detect \
  0x00000 nodemcu_float_YYYYMMDD.bin
```

## Si el firmware viene en varios segmentos 
(menos común hoy, pero por si acaso)

```bash
esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash \
  --flash_mode dio --flash_freq 40m --flash_size detect \
  0x00000 boot_v1.7.bin  \
  0x01000 user1.bin      \
  0x7E000 blank.bin      \
  0x3FC000 esp_init_data_default.bin
  ```



# Automatizando...

```bash
cat <<'EOF' > flash_esp8266.sh
#!/usr/bin/env bash
set -euo pipefail

PORT="${1:-/dev/ttyUSB0}"
BIN="${2:-firmware.bin}"
BAUD="${3:-460800}"

if [[ ! -f "$BIN" ]]; then
  echo "ERROR: No se encontró el firmware '$BIN'"; exit 1
fi

echo ">>> Borrando flash en $PORT ..."
esptool.py --port "$PORT" --baud "$BAUD" erase_flash

echo ">>> Escribiendo $BIN a 0x00000 ..."
esptool.py --port "$PORT" --baud "$BAUD" write_flash \
  --flash_mode dio --flash_freq 40m --flash_size detect \
  0x00000 "$BIN"

echo ">>> Listo. Quita GPIO0 de GND y reinicia (RST)."
EOF

chmod +x flash_esp8266.sh
```


## USO
```bash
./flash_esp8266.sh /dev/ttyUSB0 nodemcu_float_YYYYMMDD.bin 460800
```

