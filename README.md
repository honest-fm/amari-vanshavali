# અમારી વંશાવળી — Android App

આ એક **WebView એપ** છે. એટલે એ તમારી જ વેબ એપ (Google Apps Script વાળી) ને એપની અંદર ખોલે છે.
ડેટા એ જ Google Sheet માં જ રહે છે — એપ માં કંઈ કોપી થતું નથી.

---

## 1. સૌથી સહેલી રીત — GitHub થી APK બનાવવું (₹0, કોઈ સોફ્ટવેર નહીં)

1. `github.com` પર **free account** બનાવો.
2. ઉપર જમણી બાજુ **New repository** → નામ આપો `vanshavali-app` → **Create**.
3. એ રિપોઝિટરી માં **Add file → Upload files** → આ ફોલ્ડરની **બધી ફાઈલો/ફોલ્ડર** અપલોડ કરો (આખું `Vanshavali` ફોલ્ડર નહીં, એની અંદરનું બધું) → **Commit**.
4. ઉપર **Actions** ટેબ → ડાબી બાજુ **Build APK** → જમણી બાજુ **Run workflow** → **Run**.
5. 3–5 મિનિટ પછી એ જ પેજ પર **Artifacts** માં **vanshavali-apk** દેખાશે → ડાઉનલોડ કરો (ZIP).
6. ZIP ખોલો → અંદર **app-debug.apk** હશે → એ જ તમારી એપ છે.

એ APK WhatsApp પર મોકલી શકાય. સામેના ફોનમાં "Unknown sources" માન્ય કરીને ઇન્સ્ટોલ કરવું પડશે.

---

## 2. Android Studio વાળી રીત

1. **Android Studio** ખોલો → **Open** → આ `Vanshavali` ફોલ્ડર પસંદ કરો.
2. પહેલી વાર Gradle સિંક થવા દો (internet જોઈએ).
3. **Build → Build Bundle(s)/APK(s) → Build APK(s)**.
4. APK મળશે: `app/build/outputs/apk/debug/app-debug.apk`

---

## 3. લિંક બદલવી હોય તો

ફાઈલ: `app/src/main/java/com/mansuri/vanshavali/MainActivity.java`

```java
private static final String START_URL =
        "https://script.google.com/macros/s/.../exec";
```

આ જગ્યાએ તમારી નવી લિંક મૂકો.

---

## 4. એપનું નામ બદલવું હોય તો

ફાઈલ: `app/src/main/res/values/strings.xml`

```xml
<string name="app_name">અમારી વંશાવળી</string>
```

---

## 5. ધ્યાનમાં રાખવાનું

- એપ ખૂલવા માટે **internet જરૂરી** છે (ડેટા Google Sheet માં છે).
- એપની અંદર ઉપર **Google નું banner** દેખાશે — એ Apps Script નું છે, એપમાંથી કાઢી ન શકાય.
- વેબ એપમાં સુધારો કરશો તો એપમાં **તરત** દેખાશે — નવું APK બનાવવાની જરૂર નહીં.
- APK નું નામ `app-debug.apk` છે. Play Store પર મૂકવા માટે "release" APK બનાવવું પડે (અલગ પ્રક્રિયા).

---

## 6. જો Actions ટેબમાં "Build APK" ન દેખાય તો

GitHub ના web uploader ક્યારેક છુપા ફોલ્ડર (`.github`) અપલોડ કરતું નથી. એ વખતે:

1. રિપોઝિટરીમાં **Add file → Create new file** દબાવો.
2. ફાઈલનું નામ લખો: `.github/workflows/build-apk.yml`
3. નીચેનું આખું લખાણ કોપી કરીને પેસ્ટ કરો → **Commit changes**.

```yaml
name: Build APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: '8.7'

      - name: Build debug APK
        run: gradle assembleDebug --no-daemon

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: vanshavali-apk
          path: app/build/outputs/apk/debug/*.apk
```

પછી **Actions** ટેબમાં **Build APK** દેખાશે → **Run workflow**.
