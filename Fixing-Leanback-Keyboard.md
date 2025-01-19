- Get into Waydroid system shell:
```shell
sudo waydroid shell
```

- Run the following command:
```shell
mount -o remount,rw /
sed -i 's/key 28    ENTER/key 28    DPAD_CENTER/' /system/usr/keylayout/Generic.kl
mount -o remount,ro /
exit
```

- Finally, restart the container and see if it works