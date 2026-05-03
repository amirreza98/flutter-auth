# Create a Firebase Project

# enabling Authentication and Firestore.
In the left sidebar, click "Authentication"
Click "Get started"
You'll see a list of sign-in methods — click "Email/Password"
Toggle the first switch to Enable (the top one only, ignore "Email link")
Click "Save"
You should see "Email/Password" listed as Enabled 

# Enable Firestore Database

In the left sidebar, click "Firestore Database"
Click "Create database"
It asks about security rules — choose "Start in test mode" (this allows read/write without restrictions for now)
Click "Next"
Choose any location (e.g. europe-west since you're in Berlin 🇩🇪)
Click "Enable"



# flutter create firebase_auth_demo

# dart pub global activate flutterfire_cli

# echo 'export PATH="$PATH":"$HOME/.pub-cache/bin"' >> ~/.zshrc

# source ~/.zshrc

# flutterfire --version

# curl -sL https://firebase.tools | bash

# firebase login

# flutterfire configure --project=

# Add dependencies to pubspec.yaml

# flutter pub get

# mkdir

# touch

# import and const WelcomePage(),

# user?.email ?? 'No user logged in'

# bool isLogin = true;
# final emailController = TextEditingController();
# final passwordController = TextEditingController();
# String? errorMessage;
# bool isLoading = false;

return Scaffold(
  backgroundColor: Colors.indigo.shade50,
  body: Center(
    child: SingleChildScrollView(
      padding: const EdgeInsets.all(24),
      child: Card(
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(16),
        ),
        child: Padding(
          padding: const EdgeInsets.all(28),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Icon(Icons.lock_rounded,
                  size: 64, color: Colors.indigo.shade400),
              const SizedBox(height: 12),
              Text(
                isLogin ? 'Sign In' : 'Create Account',
                style: const TextStyle(
                    fontSize: 24, fontWeight: FontWeight.bold),
              ),
            ],
          ),
        ),
      ),
    ),
  ),
);

# "What does isLogin ? 'Sign In' : 'Create Account' mean?" 

# Add these inside the Column children, right after the SizedBox(height: 12):
const SizedBox(height: 24),
TextField(
  controller: emailController,
  decoration: const InputDecoration(
    labelText: 'Email',
    border: OutlineInputBorder(),
  ),
),
const SizedBox(height: 16),
TextField(
  controller: passwordController,
  obscureText: true,
  decoration: const InputDecoration(
    labelText: 'Password',
    border: OutlineInputBorder(),
  ),
),

# add the error message and the submit button. Add these right after the password TextField:
dartconst SizedBox(height: 12),
if (errorMessage != null)
  Text(
    errorMessage!,
    style: const TextStyle(color: Colors.red),
  ),
const SizedBox(height: 12),
SizedBox(
  width: double.infinity,
  height: 48,
  child: ElevatedButton(
    onPressed: isLoading ? null : () {},
    style: ElevatedButton.styleFrom(
      backgroundColor: Colors.indigo,
      foregroundColor: Colors.white,
    ),
    child: isLoading
        ? const CircularProgressIndicator(color: Colors.white)
        : Text(isLogin ? 'Sign In' : 'Register'),
  ),
),

# Add this right after the ElevatedButton:
dartTextButton(
  onPressed: () {
    setState(() {
      isLogin = !isLogin;
      errorMessage = null;
    });
  },
  child: Text(
    isLogin
        ? "Don't have an account? Register"
        : 'Already have an account? Sign In',
  ),
),
 
# the submit function. Add this method inside _AuthPageState just above the build method:

Future<void> submit() async {
  setState(() {
    isLoading = true;
    errorMessage = null;
  });
  try {
    if (isLogin) {
      await FirebaseAuth.instance.signInWithEmailAndPassword(
        email: emailController.text.trim(),
        password: passwordController.text.trim(),
      );
    } else {
      await FirebaseAuth.instance.createUserWithEmailAndPassword(
        email: emailController.text.trim(),
        password: passwordController.text.trim(),
      );
    }
  } on FirebaseAuthException catch (e) {
    setState(() => errorMessage = e.message);
  } finally {
    setState(() => isLoading = false);
  }
}

# Then update the button's onPressed from () {} to submit:
onPressed: isLoading ? null : submit,

# wire everything in main.dart. Replace the whole file with:
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'firebase_options.dart';
import 'pages/auth_page.dart';
import 'pages/welcome_page.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Firebase Auth Demo',
      debugShowCheckedModeBanner: false,
      home: StreamBuilder<User?>(
        stream: FirebaseAuth.instance.authStateChanges(),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Scaffold(
              body: Center(child: CircularProgressIndicator()),
            );
          }
          if (snapshot.hasData) {
            return const WelcomePage();
          }
          return const AuthPage();
        },
      ),
    );
  }
}

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
