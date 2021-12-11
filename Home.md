Flutter Tutorial
Sarah Arnott, Hannah Cain, Hayden Garrett

# Overview
Flutter is an “open-source framework by Google for building beautiful multi-platform applications from a single codebase”. Apps created using Flutter can launch on any supported device with no code changes, and use the appearance of Google UIs so they look as pretty as Google products. Flutter is stable and reliable, because it is vetted and maintained by Google.

Using this tutorial, you will build a simple Flutter app that uses a dependency to print “new” English compound words to the screen. It showcases the Widget feature of Flutter and the hot reload ability.

The screen of your application will look similar to this when you are done:

[image I](https://github.com/hancain/swiftPokedex/blob/62e13631c40fd1da223f9b463513fa9a0ea2139e/images/357%20I.pdf)

[image description: mobile app screen with blue top bar, left-aligned text in top bar that reads "Welcome to Flutter". Centered in the middle of the screen is the word "OddSeal" in small sans serif font on a light grey background.]

# Getting Started
To use this tutorial, you will need to install [Android Studio](https://developer.android.com/studio/) and [Flutter](https://docs.flutter.dev/get-started/install).

## Flutter Installation
Download Flutter ; we recommend saving it under C drive / users / its own folder
Run ‘flutter doctor’ in the flutter console (program found inside flutter downloaded folder)
Fix problems with ‘flutter doctor’ command, to help set up using Flutter
If 'flutter doctor' gives "cmdline-tools component is missing" error
1) In Android Studio, open SDK manager
2) Open the SDK Tools tab in menu
3) Check "Android SDK Command-line Tools (latest)" and hit apply
4) Hit okay

Now update path:
1) In the start bar, search 'env' and select "Edit environment variables for your account"
2) Under user variables, look for entry called "path"
3) If it exists (it should if you have any other IDEs, such as IntelliJ), add a new entry to that path entry. If not, create the variable.
4) Set this new entry as the path to your flutter\bin folder (mine was C:\Users\[username]\Documents\flutter\bin)
Close and reopen your consoles and try ‘flutter doctor’ again

If 'flutter doctor' gives "android license status unknown" error
1) Run 'flutter doctor --android-licenses' in flutter console
2) If that gives you "JAVA_HOME is set to an invalid directory: C:\Program Files\Java\[version]\bin;"
1) In start bar search 'env' and select "Edit environment variables for your account"
2) Edit the variable called "JAVA_HOME"
3) Get rid of "\bin;" at the end of the path
4) Reopen flutter console and run 'flutter doctor --android-licenses'
5) Hit 'y' over and over to accept licenses
6) Run 'flutter doctor'


Create “new flutter project” in Android Studio

Use [...] button to navigate SDK path to where you installed “flutter” folder

Check boxes for platform, language, etc depending on your needs

Name the project “compound_word_inventer”

Create the project based on the “Flutter Application” option

## Coding with Flutter: Dart language

You can’t use Flutter without the programming language Dart, which all Flutter applications are written in. For this project, we learned Dart using the tutorial [here](https://www.educative.io/courses/learn-dart-first-step-to-flutter). In this tutorial, all Dart code will be provided, so learning Dart is not a prerequisite.

# Coding the Tutorial
Once you have everything installed and have created your project, it will take Android Studio a few minutes to get everything set up. Once the loading bars are no longer appearing in the lower right corner of the IDE, if you have a bunch of files in the project structure, you should be ready to start coding.

You’ll mostly be working with lib/main.dart, the file where the main dart code exists. The first step of this tutorial is to delete all of the code inside lib/main.dart, and replace it:

```import 'package:flutter/material.dart';

void main() => runApp(MyApp()); //instantiates the class defined V

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Compound Word Inventor',
      home: Scaffold(
        appBar: AppBar(
          title: const Text('Compound Word Inventor'),
        ),
        body: const Center(
          child: Text('Compound Word Inventor'),
        ),
      ),
    );
  }
}
```


This code creates a stateless widget to act as the app screen, using a Material app with a segmented constructor that sets the app’s top bar, title, and body text. Almost everything in Flutter is a widget. 

At this point, you should be able to run your app in Android Studio. To do this, you can either run an AVD and attach it to that virtual device, or you can choose to run it on your browser by selecting from the drop-down menu. Flutter allows you to run the app locally on Google Chrome, which is what we recommend for this tutorial. Your app should look like this on Chrome when you hit the green “run” button on Android Studio:

[image II](https://github.com/hancain/swiftPokedex/blob/master/images/357%20II.pdf)

[image description: tab in Google Chrome web browser. The tab text reads "Welcome to Flutter". The URL indicates that this is from localhost. The web page has a blue bar similar to the previous image, but this one has centered text and reads "Compound Word Inventor". Centered in the middle of the web page is the text "Compound Word Inventor" in small sans serif font on a light grey background.]

For the next stage of the tutorial, you will be using a Dart Package called english_words. To use this package:

Add english_words to your Flutter dependencies in the pubspec.yaml file of your project:

```dependencies:
    flutter:
        sdk: flutter
    english_words: ^4.0.0
```

Android Studio should prompt you that this is not installed, and offer a “pub get” button. Click on this button to actually install the package.

Import the package using an import statement in lib/main.dart:

```import 'package:english_words/english_words.dart';
import 'package:flutter/material.dart';
```

Now you can use the package.

In your lib/main.dart file, within your class, make the changes so that the code looks like this:
```class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
*final compoundWord = WordPair.random();*
    return MaterialApp(
      title: 'Compound Word Inventor',
      home: Scaffold(
        appBar: AppBar(
          title: const Text('Welcome to Flutter'),
        ),
        body: ~~const~~ Center(
          child: Text(*compoundWord.asPascalCase*),
          *style: TextStyle(fontSize: 30), //increases font size* 
        ),
      ),
    );
  }
}
```

Now, run your app if it’s not already running, or hit “rerun” in Android Studio to use the hot reload feature of Flutter. This feature allows you to run your app with the code changes, without losing the previous state of your app and having to start over from the beginning screen (this is more useful for a complicated app). Every time you hit rerun to trigger a hot reload of your app, a different compound word should appear.

Your app should now look like this on Chrome:

[image description: a Google Chrome tab identical to the previous one described, but the text centered in the web page is larger and reads "WillDepth".]

## Further Discussion & Conclusions

If your app looks similar to the above image and runs without error, congratulations! You have successfully completed this tutorial. You: 
* Created a Flutter app.
* Wrote Dart code using snippets provided.
* Leveraged an external, third-party library.
* Used the hot reload feature for more convenient development.
* Invented a lot of new, silly compound words to impress your friends.

To learn more about Flutter and Dart, visit the websites linked previously in this tutorial. The writers of this tutorial also have a Flutter app that uses PokeAPI to show a Pokedex from the Nintendo series Pokemon! Check that out in this repository.

As an alternative to using Flutter, some programmers use React Native, which was created by Facebook. This platform also allows you to write a single code base and deploy to multiple devices, and is also open source with a large community of developers supporting it. However, there are a few issues associated with it: it’s still in beta, so it lacks some security and out-of-the-box features; native iOS and Android developers are often required for more complex app features; the JavaScript it’s based on doesn’t handle complex computations very well; and it lacks official documentation for contiguous integration and delivery of app updates. To learn more about comparing Flutter and React Native, go [here](https://blog.back4app.com/flutter-vs-react-native/).

Have fun learning more about Flutter, Dart, and other ways to create beautiful cross-platform apps from one code base.
