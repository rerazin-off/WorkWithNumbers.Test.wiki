# Установка пакета

Запустите командную строку в основной папке вашего проекта (в папке с файлом **.csproj**) и введите команду:

`dotnet nuget add source "https://nuget.pkg.github.com/rerazin-off/index.json" \`
  `--name github \`
  `--username rerazin-off \`
  `--password YOUR_GITHUB_TOKEN \`
  `--store-password-in-clear-text`

**YOUR_GITHUB_TOKEN** - ваш созданный токен в проекте на github куда вы отправляете свой проект

После этого в этой же командной строке вам нужно ввести следующую команду:

`dotnet add package LibraryIntigersAndRealNumbers --version 1.0.0`