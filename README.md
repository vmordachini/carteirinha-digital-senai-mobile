# SENAI Digital Student ID · Carteirinha Digital SENAI

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white) ![Hilt](https://img.shields.io/badge/Hilt-DI-orange?style=flat-square)

[English](#english) · [Português](#português)

## English

Native Android app that works as the digital student ID for SENAI-SP students. The UI is fully declarative (Jetpack Compose) and the code follows a layered structure (data, domain, presentation).

### Screens

- **Login:** the student signs in; the session token is stored with DataStore.
- **Home:** entry point to the app's sections.
- **Student ID:** the digital card with the student's data and a QR code (generated with ZXing).
- **Student data:** profile and personal information.
- **Course units:** list of the student's course units (currently served by a fake repository).
- **Settings.**

### Tech stack

- Kotlin, Jetpack Compose, Material 3, Navigation Compose
- MVVM with ViewModels and use cases
- Hilt for dependency injection
- Retrofit, OkHttp (auth interceptor and logging), Gson
- Room for local storage of the student's data, DataStore for preferences and token
- Coil for images, ZXing for QR codes
- minSdk 24, targetSdk 36

### Running

1. Open the project in Android Studio and wait for Gradle to sync.
2. Run the `app` configuration on an emulator or device.

The API base URL in `RetrofitClient.kt` is a placeholder (`api.exemplo-senai.com.br`). Point it at a real back-end before testing the login.

## Português

Aplicativo Android nativo que funciona como carteirinha digital de estudante para alunos do SENAI-SP. A interface é toda declarativa (Jetpack Compose) e o código segue uma estrutura em camadas (data, domain, presentation).

### Telas

- **Login:** o aluno entra no app; o token da sessão fica salvo no DataStore.
- **Home:** ponto de entrada para as seções do app.
- **Carteirinha:** o cartão digital com os dados do aluno e um QR code (gerado com ZXing).
- **Dados do aluno:** perfil e informações pessoais.
- **Unidades curriculares:** lista das unidades curriculares do aluno (por enquanto vem de um repositório fake).
- **Configurações.**

### Tecnologias

- Kotlin, Jetpack Compose, Material 3, Navigation Compose
- MVVM com ViewModels e use cases
- Hilt para injeção de dependência
- Retrofit, OkHttp (interceptor de autenticação e logging), Gson
- Room para guardar os dados do aluno localmente, DataStore para preferências e token
- Coil para imagens, ZXing para QR code
- minSdk 24, targetSdk 36

### Como rodar

1. Abra o projeto no Android Studio e espere o Gradle sincronizar.
2. Rode a configuração `app` em um emulador ou dispositivo.

A URL base da API em `RetrofitClient.kt` é um placeholder (`api.exemplo-senai.com.br`). Aponte para um back-end real antes de testar o login.
