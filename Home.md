Welcome to the provider-example wiki!

This app has to screens, on the first screen you have a list of Users, on the second screen you can add an user. When you add a user on the second screen, the list on the first screen wil be updated.

This app uses Provider 4.3.3 for managing the state of the app.

[About Provider](https://pub.dev/packages/provider)

First at all, you need to install provider in your pubspec.yml. Add to the dependences:

`provider: ^4.3.3`

You can see in the code that on the root of the widgets tree I use:

`ChangeNotifierProvider`

for comunicate widgets on both screens.

I use the class: `UsersProvider` to notify when an user is added to the list, it will be made for the `notifyListeners();` on the method `addUser`

To recover the list of users in any widget, I use:

`final UsersProvider usersProvider = Provider.of<UsersProvider>(context);`