# Resumee App (Flutter)

A mobile resume / portfolio app built with Flutter. Instead of a static text resume, it presents a profile in a small dark-themed UI with a home screen, an about screen and a projects list.

![App screenshots: home, about and projects screens](join.jpg)

## Features

- **Home**: profile photo with a gradient fade, name and title, and a draggable bottom sheet (snaps at 38%, 70% and 100% of the available height) showing counters (Projects, Reports, Certificates) and a "Specialized in" grid of skill tiles. A menu button in the app bar opens a pop-up with links to the other screens.
- **About Me**: greeting, name and title, a "Contact Me" button and LinkedIn / GitHub icon buttons.
- **Projects**: a scrollable list of project cards, each with language, title, description, star count and a GitHub icon.
- Named-route navigation (`home`, `about`, `projects`).

### Current state

This is a UI prototype. The content is hard-coded placeholder data in the screen files (the skill tiles all read "Android", and the project entries are sample text), and the "Contact Me", LinkedIn and GitHub buttons do not have any action wired up yet. There is no backend or network access.

## Tech stack

- Flutter / Dart (Dart SDK `>=2.18.1 <3.0.0`, per `pubspec.yaml`)
- [`sliding_sheet`](https://pub.dev/packages/sliding_sheet) for the draggable bottom sheet
- [`font_awesome_flutter`](https://pub.dev/packages/font_awesome_flutter) for the LinkedIn and GitHub icons
- `cupertino_icons`, `flutter_lints`

## Getting started

Prerequisites: a Flutter SDK that includes a Dart 2.x release (for example Flutter 3.7.x, which is what the CI workflow uses) and an emulator or device. A newer Flutter with Dart 3 will not satisfy the SDK constraint in `pubspec.yaml` unless you raise it.

```bash
flutter pub get
flutter run
```

The repository also contains the standard Flutter platform folders (`android`, `ios`, `web`, `windows`, `linux`, `macos`). The screenshots above were taken on an Android device; the other platforms have not been tested.

## Project structure

```
lib/
  main.dart       App entry point and named routes
  home.dart       Home screen (profile, sliding sheet, stats, skill tiles)
  about.dart      About screen (greeting, contact button, social icons)
  projects.dart   Projects screen (list of project cards)
assets/
  pic.png         Profile image used on the home and about screens
test/
  widget_test.dart  Default Flutter template test (see Known issues)
android/ ios/ web/ windows/ linux/ macos/   Generated platform runners
```

## Known issues

- `test/widget_test.dart` is the unmodified Flutter counter template and refers to a `MyApp` widget that does not exist in this app, so `flutter test` and `flutter analyze` report errors for that file.
- Buttons for contact and social links are placeholders.

## CI

`.github/workflows/ci.yml` runs `flutter pub get` and `flutter analyze` on pushes to `main` and on pull requests. The analyze step is set to `continue-on-error` because of the pre-existing analyzer findings listed above.

## License

Released under the MIT License - see [LICENSE](LICENSE).
