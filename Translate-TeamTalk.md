In order to translate TeamTalk to your language please request to become member of [@BearWare/translators](https://github.com/orgs/BearWare/teams/translators).

## Translating TeamTalk for iPhone and iPad

To see the latest translation files look in to the [iTeamTalk project files](https://github.com/BearWare/TeamTalk5/tree/master/Client/iTeamTalk/iTeamTalk). In this folder each language has a prefix with the language id followed by ".lproj", e.g. ru.lproj for Russian. If you look inside a language folder you'll find [Main.strings](https://github.com/BearWare/TeamTalk5/blob/master/Client/iTeamTalk/iTeamTalk/en.lproj/Main.strings) and [Localizable.strings](https://github.com/BearWare/TeamTalk5/blob/master/Client/iTeamTalk/iTeamTalk/en.lproj/Localizable.strings) which contains the text items which need to be translated. The items that are not yet translated contain the original English sentence. Here's an example:
```
/* server entry */
"Host address" = "Host address";
```

## Translating TeamTalk for Android

Open the "res" folder of the [TeamTalkAndroid project](https://github.com/BearWare/TeamTalk5/tree/master/Client/TeamTalkAndroid/src/main/res). Each language here is located in a folder called "values" followed by language ID, e.g. [`values-ru`](https://github.com/BearWare/TeamTalk5/tree/master/Client/TeamTalkAndroid/src/main/res/values-ru) for Russian. In the [`values`](https://github.com/BearWare/TeamTalk5/blob/master/Client/TeamTalkAndroid/src/main/res/values) folder you'll find a file called [strings.xml](https://github.com/BearWare/TeamTalk5/blob/master/Client/TeamTalkAndroid/src/main/res/values/strings.xml) which contains the text items which need to be translated. The reference translating for each new language is located in the "values" folder and contains the English names for each text item.

The simplest way to translate TeamTalk for Android is to [download Android Studio](https://developer.android.com/studio) and use its built-in translation editor. First open [TeamTalkAndroid project](https://github.com/BearWare/TeamTalk5/tree/master/Client/TeamTalkAndroid) in Android Studio. Afterwards follow [this guide](https://phrase.com/blog/posts/android-how-to-translate-apps-in-android-studio/) on how to use the translation editor in Android Studio.

## Translating TeamTalk for macOS, Windows and Linux

Please checkout this [tutorial](http://bearware.dk/?page_id=362).

The latest language files can be found [here](https://github.com/BearWare/TeamTalk5/blob/master/Client/qtTeamTalk/languages).
