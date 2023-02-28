It would be really awesome to offer **PRemoteM** in many different languages! So you're really Welcome to translate **PRemoteM** in your (native) language, but don't worry there are just a few strings.

# How to?

1. fork or download [glossary_for_PRemoteM.csv](https://github.com/1Remote/PRemoteM/blob/dev_net6/Ui/Resources/Languages/glossary_for_PRemoteM.csv)
2. open the [glossary_for_PRemoteM.csv](https://github.com/1Remote/PRemoteM/blob/dev_net6/Ui/Resources/Languages/glossary_for_PRemoteM.csv) by Excel or something.
3. Add a new cloumn for your new language & Fill in the blanks.
4. (optional/recommend) Run the python script [run_google_translate.bat](https://github.com/1Remote/PRemoteM/blob/dev_net6/Ui/Resources/Languages/run_google_translate.bat), it will analysis the glossary you edited, and fill the blank in it (using Google translate). Then new `.xaml` and `LanguagesList.cs` will be generated.

   You may have to edit or remove the proxy in the script:

   https://github.com/1Remote/PRemoteM/blob/dev_net6/Ui/Resources/Languages/glossary_maker.py#L142-L144

   Note: don't edit any `.xaml` / `.cs` files directly, they are only disposable (see https://github.com/1Remote/PRemoteM/commit/d03ab3b989e096a295f2a2ec1829862b20642f66) renders from glossary csv file.

   **See all this below were generated, do not edit any of them.**

   ![image](https://user-images.githubusercontent.com/10143738/179880239-400b87b0-deed-4ab9-b73d-df34994d41c6.png)

5. push the glossary file back:

   1. send the new file to me(veckshawn@gmail.com)

   2. (recommend) Start a new pull requests.

6. Edit this page, add your name :)

If you want to have .xaml file rendered too:
Once you done the edit of [glossary](https://github.com/1Remote/PRemoteM/blob/dev_net6/Ui/Resources/Languages/glossary_for_PRemoteM.csv) then run the script [run_google_translate.bat](https://github.com/1Remote/PRemoteM/blob/dev_net6/Ui/Resources/Languages/run_google_translate.bat), and it will create a new resource file for you.


# Currrent contributors

If you'd like to help out, please add your name and how we can contact you to this list. And thank you!

- Arabic

  - [ ] ar-DZ
  - [ ] ar-SA
  - [ ] ...

- Bangla

  - [ ] bn-BD
  - [ ] bn-IN

- Chinese

  - [x] [zh-CN](../tree/dev_net6/Ui/Resources/Languages/zh-cn.xaml) (@[Shawn](https://github.com/VShawn))
  - [ ] zh-TW (@[yrctw](https://github.com/yrctw))
  - [ ] zh-HK

- Czech

  - [x] cs-CZ (@[p-bo](https://github.com/p-bo))

- Dutch

  - [ ] nl-BE
  - [ ] nl-NL

- English

  - [x] [en-US](../tree/dev_net6/Ui/Resources/Languages/en-us.json) (@[Shawn](https://github.com/VShawn) @[majkinetor](https://github.com/majkinetor) @[luki1412](https://github.com/luki1412))
  - [ ] ...

- French

  - [ ] [fr-FR](../tree/dev_net6/Ui/Resources/Languages/fr-fr.json) (@Vincent)
  - [ ] ...

- German

  - [x] [de-DE](../tree/dev_net6/Ui/Resources/Languages/de-de.json)(@[NAV-Management](https://github.com/NAV-Management))
  - [ ] ...

- Italian

  - [ ] it-IT
  - [ ] ...

- Japanese

  - [x] ja-JP VShawn by Google translate.

- Korean

  - [ ] ko-KR

- Spanish

  - [ ] es-ES
  - [ ] es-MX
  - [ ] es-AR
  - [ ] ...

- Portuguese

  - [x] pt-BR (@[KernelGM](https://github.com/KernelGM))

- Swedish
  - [ ] sv-SE

- Ukrainian
  - [x] uk-UA 

