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

You’ll mostly be working with lib/main.dart, the file where the main dart code exists. First thing’s first is that you will want to delete everything in lib/main.dart, from there you can begin writing your app! Start with importing flutter, instantiating a main instance, and creating a class for your app:

`import 'package:flutter/material.dart';`
`import 'package:flutter/services.dart';`

`//main instance`
`void main() => runApp(const MyApp());`

`class MyApp extends StatefulWidget {`
  `const MyApp({Key? key}) : super(key: key);`

  `@override`
  `_MyAppState createState() => _MyAppState();`
`}`

`class _MyAppState extends State<MyApp> {`
  `@override`
  `Widget build(BuildContext context) {`
	`return MaterialApp(`
        `title: 'My App',`
  	`home: Scaffold(`
          `//To be filled in next step`
        `),`
        `);`
  `}`
`}`

Now inside your Scaffold instance, you want to add an app bar and body widgets for the screen. The body includes a text input and a text display: 

`appBar: AppBar(`
      	`title: const Text('My App'),`
    	`),`
    	`body: Column(`
	 `// centers the content on the screen`
         `mainAxisAlignment: MainAxisAlignment.center,`
         `crossAxisAlignment: CrossAxisAlignment.center,`
	 `// list of children widgets `
             `children: <Widget>[`
               `TextField(`
                 `controller: inputController,`
                 `decoration: const InputDecoration(`
                   `border: OutlineInputBorder(),`
                   `labelText: 'Hello',`
                 `),`
                 `onChanged: (text) {`
 	           `setState(() {});`
       	         `},`
               `),`
    	      `Text('Say hello!’)`
             `]`
       `)`
`)`

A Flutter UI is made out of widgets. Above we are adding the appBar and body widgets to our application. Widgets are classes that can contain other widgets to build an app hierarchy, hence why we declared our app class to extend on “StatefulWidget” -- the app itself is a big widget! 

Now you can run your app in android studio. To do this, you can either run an AVD and attach it to that virtual device, or you can choose to run it on your browser by selecting from the drop-down menu. Flutter allows you to run the app locally on Google Chrome, which is what we are using below. Your app should look like this on Chrome when you hit the green “run” button on Android Studio:

[Image I](https://github.com/hancain/swiftPokedex/blob/7f99b05d2f57b3bb01db113d9bf635bd3a94dd65/images/357%20I.png)

Now we can start to customize our application. To make our decimal to hex converter, we can add an external Dart Package that calculates this conversion for us. This package is called units_converter, and it can be imported to your project as follows:

Open your pubspec.yaml file in your project and add a dependency to the units_converter package:

 `dependencies:`
	`flutter:`
		`sdk: flutter`
	`units_converter: ^1.1.0 # add this line`

Next, android studio will prompt you to update your installed packages. You can do this by hitting “pub get” on the prompt, or typing this in your terminal:

`$ dart pub get`

Now you should have successfully linked units_converter to your project!

Next we want to use the units_converter functionality in our code.
Start by adding the following imports to the top of our main.dart file:

`import 'package:units_converter/units_converter.dart';`

Next we move on to our main app body, we need to set up a stated string. Inside _MyAppState{, and before the @override line, we want to insert:

`TextEditingController inputController = TextEditingController();`
`String input = '';`

Now we want to update our TextField label to prompt the user to ender a decimal number. Change the labelText line to be: 

`labelText: 'Decimal number'`

Now we need to make sure the user only enters numeric values into our text bar. In our TextField we want to decale the following properties. InputFormatter assures that our input is of a certain type, and keyboard type will pull up a numeric keyboard for mobile users:

`inputFormatters: [FilteringTextInputFormatter.digitsOnly],`
`keyboardType: TextInputType.number,`
             
Now we need to take the text and convert it to hex! Inside setState((){ we want to add the next lines that use our conversion package: 

`var number = NumeralSystems()..convert(NUMERAL_SYSTEMS.decimal, text);`
`input = number.hexadecimal.stringValue!;`
               
Lastly we need to show our new value in our text output. Update your Text item as follows:

`Text('Hexadecimal: ' + input)`

Double check that your code looks as follows:

```import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:units_converter/units_converter.dart';

void main() => runApp(const MyApp());

class MyApp extends StatefulWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  _MyAppState createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  TextEditingController inputController = TextEditingController();
  String input = '';

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'My App',
      home: Scaffold(
          appBar: AppBar(
            title: const Text('My App'),
          ),
          body:Column(
              mainAxisAlignment: MainAxisAlignment.center,
              crossAxisAlignment: CrossAxisAlignment.center,
              children: <Widget>[
            TextField(
              controller: inputController,
              decoration: const InputDecoration(
                border: OutlineInputBorder(),
                labelText: 'Decimal number',
              ),
              inputFormatters: [FilteringTextInputFormatter.digitsOnly],
              keyboardType: TextInputType.number,
              onChanged: (text) {
                setState(() {
                  var number = NumeralSystems()..convert(NUMERAL_SYSTEMS.decimal, text);
                  input = number.hexadecimal.stringValue!;
                });
              },
            ),
            Text('Hexadecimal: ' + input)
          ])),
    );
  }
}```

Now, run your app if it’s not already running, or hit “rerun” in Android Studio to use the hot reload feature of Flutter. This feature allows you to run your app with the code changes, without losing the previous state of your app and having to start over from the beginning screen (this is more useful for a complicated app). Every time you hit rerun to trigger a hot reload of your app, a different funny word should appear.

Your app should now look like this on Chrome:

[Image II](https://github.com/hancain/swiftPokedex/blob/7f99b05d2f57b3bb01db113d9bf635bd3a94dd65/images/357%20II.png)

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
