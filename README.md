# agora-armv7

**CI-репозиторий для автоматической сборки Agora (LLM-клиент) под архитектуру `armeabi-v7a` с поддержкой root/Termux sandbox (proot + llama.cpp).**

Публикует готовые debug APK в GitHub Releases на каждый push.

## 🎯 Назначение

Официальный релиз Agora не включает сборку для 32-битной архитектуры ARMv7 (используется на старых устройствах и в Termux/proot окружениях). Этот репозиторий:

1. Берёт исходный код Agora с закреплённого коммита (`newo-ether/Agora@c9437bfd`)
2. Накладывает два патча:
   - **armv7.patch** — адаптация под `armeabi-v7a` (NDK, CMake, зависимости)
   - **fix-kleidiai.patch** — исправление сборки `kleidiai` (SIMD-интринсики для ARMv7)
3. Собирает **PRoot runtime** (proot + talloc) для `armeabi-v7a` и `arm64-v8a`
4. Скачивает **sherpa-onnx AAR** с предобученными моделями для `armeabi-v7a`
5. Собирает **debug APK** (fdroid flavour: `armeabi-v7a` + `x86_64`)
6. Публикует APK в **rolling release** `armv7-debug`

## 📦 Что в APK

* **Agora** — LLM-клиент с поддержкой MCP, локальных моделей, инструментов
* **llama.cpp** — inference engine, собранный с `GGML_USE_CPU_KLEIDIAI` для ARM SIMD
* **proot** — userspace chroot/ptrace эмуляция root (для Termux sandbox)
* **sherpa-onnx** — offline ASR/TTS (если включено)
* **Архитектуры**: `armeabi-v7a` (основная цель) + `x86_64` (для эмуляторов CI)
* **Минимальная версия**: Android 8.0 (API 26)

## 🔧 Патчи

| Файл | Описание |
|------|----------|
| `armv7.patch.b64` | Base64+gzip патч: изменяет `build.gradle.kts`, `CMakeLists.txt`, `gradle.properties` для добавления `armeabi-v7a` в `abiFilters`, настройки NDK toolchain, исправление путей к библиотекам |
| `fix-kleidiai.patch.b64` | Base64+gzip патч: исправляет `kai_cast_f16_f32` → `kai_cast_bf16_f32` в `kleidiai` (ARMv7 не имеет нативного FP16, используется BF16 эмуляция) |

**SHA256 патчей** (проверяются в CI):
```
armv7.patch.b64:      10988727a047046c3d0be52ff53f0cafa04a19f70f34db5694be498022715120
fix-kleidiai.patch.b64: 35383390e0a5a58eb2f91db5235a490e6373f5fc834bea9bcf4532703ff64c82
```

## ⚙️ CI / CD (`.github/workflows/build-armv7.yml`)

**Триггеры**: push в `main`, `workflow_dispatch` (ручной запуск)

**Шаги сборки**:

1. **Checkout** Agora с `submodules: recursive` на закреплённом SHA
2. **Fetch patches** — скачивает base64-патчи из этого репо, проверяет SHA256, декодирует, применяет через `git apply`
3. **Setup** — JDK 21 (Temurin), Android SDK (platform-tools + NDK 28.2.13676358), Gradle
4. **Fetch sherpa-onnx AAR** — `./.github/fetch-sherpa-aar.sh` (скачивает AAR с `armeabi-v7a`)
5. **Build PRoot** — `./build-proot.sh` собирает `libproot_exec.so`, `libproot_loader.so`, `libtalloc.so` для `armeabi-v7a` + `arm64-v8a`
6. **Build APK** — `./gradlew assembleFdroidDebug --max-workers=2` (fdroid flavour без проприетарных зависимостей)
7. **Verify packaging** — проверяет, что в APK ≥5 библиотек `lib/armeabi-v7a/` и есть `libproot_exec.so`, `libproot_loader.so`, `libtalloc.so`
8. **Upload artifacts** — APK + build log
9. **Publish to release** — rolling release `armv7-debug` (создаёт/обновляет)
10. **Report failure as issue** — при падении создаёт Issue с логами ошибок

**Таймаут**: 90 минут
**Concurrency**: отменяет предыдущие запуски для той же ветки

## 📥 Скачать APK

Свежая debug-сборка:
```
https://github.com/ac5137143-art/agora-armv7/releases/tag/armv7-debug
```

## 🛠️ Локальная сборка (для разработчиков)

```bash
# Клонировать Agora
cd /tmp
repos clone newo-ether/Agora --recursive
cd Agora

# Наложить патчи
curl -fsSL -o /tmp/armv7.patch.b64 https://raw.githubusercontent.com/ac5137143-art/agora-armv7/main/armv7.patch.b64
curl -fsSL -o /tmp/fix-kleidiai.patch.b64 https://raw.githubusercontent.com/ac5137143-art/agora-armv7/main/fix-kleidiai.patch.b64
base64 -d /tmp/armv7.patch.b64 | gunzip > /tmp/armv7.patch
base64 -d /tmp/fix-kleidiai.patch.b64 | gunzip > /tmp/fix-kleidiai.patch
git apply /tmp/armv7.patch
git apply /tmp/fix-kleidiai.patch

# Собрать proot (требует NDK)
export ANDROID_NDK_HOME=$ANDROID_HOME/ndk/28.2.13676358
chmod +x ./build-proot.sh
./build-proot.sh

# Скачать sherpa-onnx AAR
bash ./.github/fetch-sherpa-aar.sh

# Собрать APK
chmod +x ./gradlew
./gradlew assembleFdroidDebug
```

## ⚠️ Известные проблемы

* **CI падает на `x86_64`** (Issue #1): ошибка `kai_cast_f16_f32` undefined — `kleidiai` не собирается для x86_64 в текущем NDK. Патч `fix-kleidiai.patch` исправляет только `armeabi-v7a`. Решение: отключить `x86_64` из `abiFilters` или доработать патч.
* **Требуется NDK 28.2.13676358** — жёстко зафиксирован в workflow
* **Agora upstream** — при обновлении upstream могут сломаться патчи (нужен rebase)

## 📁 Структура репозитория

```
agora-armv7/
├── .github/
│   ├── workflows/
│   │   └── build-armv7.yml      # Основной CI workflow
│   └── fetch-sherpa-aar.sh      # Скрипт скачивания sherpa-onnx AAR
├── armv7.patch.b64              # Base64+gzip патч для ARMv7
├── fix-kleidiai.patch.b64       # Base64+gzip фикс Kleidiai для ARMv7
├── build-proot.sh               # Сборка PRoot runtime (proot + talloc)
└── README.md
```

## 🔗 Связанные проекты

* **Agora upstream**: https://github.com/newo-ether/Agora
* **llama.cpp**: https://github.com/ggerganov/llama.cpp (kleidiai backend)
* **PRoot**: https://proot-me.github.io/
* **sherpa-onnx**: https://github.com/k2-fsa/sherpa-onnx

## 📄 Лицензия

Наследует лицензии upstream: Agora (Apache-2.0), llama.cpp (MIT), proot (GPL-2.0), sherpa-onnx (Apache-2.0).

---

*agora-armv7 — инфраструктурный репозиторий для CI-сборки ARMv7-порта Agora. Полезен для владельцев старых Android-устройств и пользователей Termux/proot.*

**Topics**: `android`, `armv7`, `armeabi-v7a`, `ci`, `llama-cpp`, `proot`, `termux`, `agora`, `llm`, `native-build`