# Sniffing Android app traffic

Since december 2016, N26 add [Certificate Pinning](https://www.owasp.org/index.php/Certificate_and_Public_Key_Pinning) on their mobile app.

A classic MITM with ssl proxying is not enough.
The client app check if the distance certificat match with a local hash inside the apk. If the hash mismatch, connexion can not be etablish.

## Requirement

+ an HTTPS proxy like [Betwixt](https://github.com/kdzwinel/betwixt) (or Charle, Fiddler)
+ [apktool](https://github.com/iBotPeaches/Apktool)
+ Java / Android SDK (for `keytool` / `apksigner`)

## Preparation

### APK

Get the latest apk on https://apps.evozi.com/apk-downloader/?id=de.number26.android

### MITM certificate hash

Get the proxying hash certificate with

```
openssl x509 -in ~/.config/betwixt/ssl/certs/api.tech26.de.pem -pubkey -noout | openssl rsa -pubin -outform der | openssl dgst -sha1 -binary | openssl enc -base64
```

If the file is missing, start your proxy, then go to `api.tech26.de` on mobile to force create it.


### APK signing (Optionnal)

You should have `debug.keystore` with Android studio (`~/.android/debug.keystore`)

Otherwise, you can generate one with:

```
keytool -genkey -v -keystore key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias key
```

## Patch the APK

### Decompile

`./apktool d de.number26.android.apk -o out`

### Change ssl hash

At the time of writing, the hash is `VkgehdCFvf+l03Trj3HeqXtAHhU=`. It can change one day. 
To check the latest hash, use the command below:

```
openssl s_client -connect api.tech26.de:443 | openssl x509 -pubkey -noout | openssl rsa -pubin -outform der | openssl dgst -sha1 -binary | openssl enc -base64
```

Then replace the hash with yours (get previously). here it was on the `out/smali/de/number26/machete/android/refactor/a/a/b/l.smali` file, but it can be different.

### Build & Sign

Re-build with

```
./apktool b out -o n26-unsigned.apk
```

then sign it with (adapt if you use another keystore)

```
apksigner sign -ks key.jks --out n26-signed.apk n26-unsigned.apk
```

Check you file

```
jarsigner -verify -verbose -certs n26-signed.apk
```

## Run

Install the `n29-signed.apk`

```
adb install n29-signed.apk
```

Start Betwixt (or other), set network proxy on your device with your computer IP then enjoy !
