# Flashing (FNK01044B / FNK0104B 2.8")

Flash the merged image at `0x0`. The partition table changed in v1.22.0: coming from an
older build, erase first (this deletes all settings stored on the board).

```bash
python -m esptool --chip esp32s3 -p /dev/ttyACM0 erase_flash
python -m esptool --chip esp32s3 -p /dev/ttyACM0 -b 460800 write_flash --flash_mode dio --flash_freq 80m --flash_size 16MB 0x0 maramau_fnk01044b_s3_2.8_FULL.bin
```

If the transfer stalls, add `--no-stub` and drop `-b 460800`.
