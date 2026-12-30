# Paperflip

[![pub package](https://img.shields.io/pub/v/paperflip.svg)](https://pub.dev/packages/paperflip)
[![pub points](https://img.shields.io/pub/points/paperflip)](https://pub.dev/packages/paperflip/score)
[![CI](https://github.com/jeryjohn/paperflip/actions/workflows/ci.yml/badge.svg)](https://github.com/jeryjohn/paperflip/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Realistic, book-like page turns for Flutter.**

I built Paperflip to make turning a digital page feel a little more like turning a real one. What started as a page-curl experiment has grown into a reusable Flutter package for reading PDFs, EPUBs and creating your own books with custom widgets.

All three use the same mesh-based 3D rendering engine, so you can bring the same page-turning experience to different kinds of content.

<table>
  <tr>
    <th align="center">PDF</th>
    <th align="center">EPUB</th>
    <th align="center">Custom widgets</th>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/jeryjohn/paperflip/main/doc/demos/pdf.gif" width="240" alt="PDF demo: dragging pages to curl them, then jumping to page 23"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/jeryjohn/paperflip/main/doc/demos/epub.gif" width="240" alt="EPUB demo: page curls, font size changes that reflow the text, and light, sepia and dark themes"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/jeryjohn/paperflip/main/doc/demos/custom.gif" width="240" alt="Custom widget demo: page curls, the curl animation switched off and on, and jumps to the last and first page"></td>
  </tr>
</table>

> Paperflip is still in its early stages. There is plenty of room for improvement, and some APIs may change before version `1.0.0`.

## Features

- **3D page curl:** the page bends like a sheet of paper, with perspective, lighting and shadows. The text and images move with it.
- **Drag to turn:** drag from a corner to peel the page, or from the middle to curl the whole sheet. The animation settles naturally when you let go.
- **PDF support:** read PDF documents from bundled assets, local files, URLs or bytes using [`pdfrx`](https://pub.dev/packages/pdfrx).
- **EPUB support:** adjust the font size, line height, margins, font family and reading theme. The text reflows while keeping your place in the book.
- **Custom pages:** build your own books, catalogs, magazines or other page-based layouts using regular Flutter widgets. The resting page remains a live widget.
- **Programmatic control:** turn pages, jump directly to a page, listen for navigation changes, or adjust the animation at runtime.
- **Ready-to-use PDF reader:** `PaperFlipReader` comes with its own controls, zoom, a page picker and a lightweight mode for low-memory Android devices.
- **Volume-button navigation:** optionally turn pages with the volume buttons on Android and, on a best-effort basis, iOS.

## Platform support

| Platform | Reader and page curl | Volume buttons (opt-in) |
| :--- | :--- | :--- |
| **Android** | Supported | Supported |
| **iOS** 13.0+ | Supported | Best-effort, [see below](#volume-buttons) |
| **macOS** 10.15+ | Supported | Not available |

Paperflip requires Flutter 3.41+ and Dart 3.10+ (within the supported Dart 3.x SDK range). Web, Windows and Linux are not officially supported yet. The current CI workflow checks the example web build.

## Getting started

Add Paperflip to your Flutter project:

```bash
flutter pub add paperflip
```

Then import the package wherever you need it:

```dart
import 'package:paperflip/paperflip.dart';
```

Paperflip also exports `pdfrx`, which means you can use the `PdfDocumentRef` classes without adding another dependency.

If you load documents over the network, make sure your app has the appropriate permissions:

- **Android:** `<uses-permission android:name="android.permission.INTERNET"/>` in `android/app/src/main/AndroidManifest.xml`. Check the release manifest as well; debug and profile permissions alone are not enough.
- **macOS:** the `com.apple.security.network.client` entitlement.

## Quick start

There are three ways to use Paperflip, depending on what you want to display. Give the reader a bounded size, for example a `Scaffold` body or an `Expanded` inside a bounded layout.

### PDF

Use `PaperFlip.pdf` when you want to turn the pages of a fixed-layout PDF. Here is a simple example that loads a document from a URL.

```dart
import 'package:flutter/material.dart';
import 'package:paperflip/paperflip.dart';

class PdfScreen extends StatelessWidget {
  const PdfScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: PaperFlip.pdf(
          source: PdfDocumentRefUri(
            Uri.parse(
              'https://examplefiles.org/files/documents/pdf-sample-50-pages.pdf',
            ),
          ),
          onPageCountAvailable: (count) => debugPrint('$count pages'),
          errorBuilder: (context, error) =>
              Center(child: Text('Could not open the PDF: $error')),
        ),
      ),
    );
  }
}
```

| Load from | Source |
| :--- | :--- |
| Asset | `PdfDocumentRefAsset('assets/books/sample.pdf')` |
| File | `PdfDocumentRefFile('/path/to/sample.pdf')` |
| URL | `PdfDocumentRefUri(Uri.parse('https://...'))` |
| Bytes | `PdfDocumentRefData(bytes, sourceName: 'sample.pdf')` |

### EPUB

Use `PaperFlip.epub` for books where readers should be able to change the text size and appearance. This example opens a bundled EPUB with a sepia theme.

```dart
import 'package:flutter/material.dart';
import 'package:paperflip/paperflip.dart';

class EpubScreen extends StatelessWidget {
  const EpubScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: PaperFlip.epub(
          source: const EpubSource.asset('assets/books/sample.epub'),
          reader: const EpubReaderSettings(
            fontSize: 18,
            theme: EpubTheme.sepia,
          ),
        ),
      ),
    );
  }
}
```

| Load from | Source |
| :--- | :--- |
| Asset | `EpubSource.asset('assets/books/sample.epub')` |
| File | `EpubSource.file('/path/to/sample.epub')` (not on web) |
| URL | `EpubSource.network('https://...', headers: {...})` |
| Bytes | `EpubSource.data(bytes, name: 'sample.epub')` |

If you already have the EPUB in memory, create your `EpubSource.data` once and reuse it. This avoids repeatedly copying the bytes and, when no explicit source ID is provided, hashing them.

For either PDF or EPUB assets, remember to register your files in `pubspec.yaml`:

```yaml
flutter:
  assets:
    - assets/books/sample.pdf
    - assets/books/sample.epub
```

Only list the assets your app actually includes.

### Custom widgets

You don't need a PDF or EPUB to use Paperflip. Give it a page count and a widget builder, and you can create your own page content.

```dart
import 'package:flutter/material.dart';
import 'package:paperflip/paperflip.dart';

class CustomBookScreen extends StatelessWidget {
  const CustomBookScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: PaperFlip.custom(
          pageCount: 6,
          pageBuilder: (context, index, constraints) {
            return ColoredBox(
              color: Colors.white,
              child: Center(child: Text('Page ${index + 1}')),
            );
          },
        ),
      ),
    );
  }
}
```

If you want the built-in page indicator for custom pages, pass a `PaperFlipController` as well.

## Controlling pages

If swiping alone isn't enough, a `PaperFlipController` gives you control over navigation in all three reader modes. Page indices start at zero.

Here's an example with a button that turns the next page:

```dart
import 'package:flutter/material.dart';
import 'package:paperflip/paperflip.dart';

class ControlledBook extends StatefulWidget {
  const ControlledBook({super.key});

  @override
  State<ControlledBook> createState() => _ControlledBookState();
}

class _ControlledBookState extends State<ControlledBook> {
  final _controller = PaperFlipController();

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: PaperFlip.custom(
        controller: _controller,
        pageCount: 20,
        pageBuilder: (context, index, constraints) =>
            Center(child: Text('Page ${index + 1}')),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _controller.flipNext,
        child: const Icon(Icons.chevron_right),
      ),
    );
  }
}
```

| Member | What it does |
| :--- | :--- |
| `flipNext()`, `flipPrev()` | Turn one page with the curl. Pass `corner:` to choose which corner lifts. |
| `nextPage()`, `previousPage()` | Move one page instantly, or with the curl if `animate: true`. |
| `jumpToPage(page)` | Go straight to a page without animation. |
| `goToPage(page)` | Animate through **every page in between**. Use `jumpToPage` for long distances. |
| `currentPage`, `pageCount`, `isAnimating` | Current state. The controller is a `ChangeNotifier`, so you can listen for changes. |
| `setFlipEnabled(bool?)`, `setFlipDuration(Duration?)` | Override the reader's animation settings at runtime. |
| `clearFlipOverrides()` | Go back to the reader's own settings. |

Navigation requests are queued rather than dropped when a turn is already in progress. For example, tapping the next button three times can turn three pages in sequence, provided there are enough pages left. You can also await `jumpToPage` or `goToPage` to wait for normal navigation to finish.

## Customizing the animation

You can change how the animation feels without having to touch the rendering engine. Pass `FlipSettings` to your reader to adjust the duration, easing, or disable the curl entirely.

```dart
PaperFlip.pdf(
  source: PdfDocumentRefAsset('assets/books/sample.pdf'),
  flip: const FlipSettings(
    duration: Duration(milliseconds: 450),
    curve: Curves.easeOut,
  ),
)
```

| `FlipSettings` | Default | Effect |
| :--- | :--- | :--- |
| `enabled` | `true` | When `false`, swipes and controller calls change pages instantly. |
| `duration` | 600 ms | Length of a turn started by the controller or a volume button. |
| `curve` | `Curves.easeInOut` | Easing for those turns. |

Dragging a page works a little differently: once you release it, a spring settles the page based on the gesture itself. The duration and easing above apply to controller- or button-triggered turns, not that spring.

If you want more control over the rendering of custom pages, you can use `MeshPaperFlip` directly. A finer mesh and a higher capture resolution can improve visual detail at the cost of additional rendering work and memory.

```dart
MeshPaperFlip(
  pageCount: 20,
  pageBuilder: (context, index, constraints) => Text('Page $index'),
  showShadow: false, // no shadow under the lifted page
  cornerGrabZone: 0, // curl the whole sheet, never just a corner
  meshColumns: 48, // a finer mesh: smoother, but more work
  capturePixelRatio: 3, // sharper pages while turning, but more memory
  contentVersion: 1, // increase when page content changes
)
```

## EPUB reader settings

An `EpubController` is useful when you want to add reading preferences to your own UI, such as a font-size slider or a theme switcher. Its settings take precedence over `reader:`.

```dart
final epub = EpubController(
  settings: const EpubReaderSettings(
    fontSize: 18,
    lineHeight: 1.6,
    margin: 24,
    theme: EpubTheme.light,
  ),
);

final reader = PaperFlip.epub(
  source: const EpubSource.asset('assets/books/sample.epub'),
  epubController: epub,
);

void makeTextBigger() => epub.zoomIn();
void useDarkTheme() => epub.setTheme(EpubTheme.dark);
```

**EPUB zoom is text resizing, not pinch-to-zoom.** The text flows into more pages when the font gets bigger, so the reader doesn't need to pan around a magnified page. Paperflip tries to keep the reader at the same place when it repaginates the book.

| Member | What it does |
| :--- | :--- |
| `zoomIn([step])`, `zoomOut([step])` | Change the font size by 2, or by `step`. Limited to 10–40. |
| `setFontSize(size)` | Set the font size, within the same limits. |
| `setLineHeight(value)`, `setMargin(value)`, `setTheme(theme)` | Change one setting. |
| `setSettings(settings)` | Replace all settings at once, including `fontFamily`. |
| `toc`, `goToChapter(tocIndex)` | Read the table of contents and jump to an entry. |
| `nextChapter()`, `previousChapter()` | Move between the book's internal documents, which usually match chapters. |
| `progress`, `totalPages`, `locator` | Reading progress (0–1), page count, and a position that survives reflow. |
| `document` | Title, author, cover image and contents, once loaded. |

Remember to dispose of controllers created by your widget when it is disposed.

## Full-screen PDF reader

If you just want a complete PDF screen without building your own reading controls, use `PaperFlipReader`. It comes with its own `Scaffold`:

```dart
const PaperFlipReader(
  title: 'My Magazine',
  pdfUrl: 'https://examplefiles.org/files/documents/pdf-sample-50-pages.pdf',
  initialPage: 1, // starts at 1 here, unlike the other readers
)
```

You can also use `pdfAssetPath` or `pdfFilePath` for local documents. On Android devices with less than 3 GB of RAM, it falls back to a standard scrolling PDF viewer. If needed, you can override the selection with `forceLightweightViewer` or `lowMemoryThresholdMB`. The standard viewer is also used in zoom mode.

## Volume buttons

Volume-button navigation is disabled by default. Enable it using `useVolumeKeys: true` if it fits your app. Volume up turns to the next page, and volume down returns to the previous page.

- **Android:** button presses turn pages and leave the volume unchanged.
- **iOS:** Paperflip can only watch for volume **changes**, so the system volume changes too. Changes from Control Center or accessories can also turn pages, and presses at minimum or maximum volume do nothing. This has not been verified on a physical device. Apple's App Review Guideline 2.5.9 restricts altering standard button behavior, so consider it before enabling this in an App Store app.

## Known limitations

Paperflip is still evolving. I want to be clear about what works today and what isn't supported yet, so you can decide whether it fits your project.

**All readers**

- One page is shown at a time, turning horizontally with left-to-right page order. There are no two-page spreads or right-to-left books.
- During a turn the moving page is a snapshot, so video and animation on it pause. Platform views such as web views and maps can appear blank in it.
- `FlipSettings.settleCurve`, `showShadow` and `showBackFace`, and the `spineColor` parameter, are accepted but have no effect yet. To hide the shadow, use `MeshPaperFlip.showShadow`.

**PDF**

- The page-curl view has no pinch zoom, text selection or tappable links. `PaperFlipReader` offers zoom in its standard viewer.

**EPUB**

- The book's CSS stylesheets are ignored. Basic HTML formatting and inline styles are kept.
- Pages are cut at a fixed height, so a line of text or an image can be split across two pages.
- The whole book is measured before the first page appears, and again after each layout or theme change. Large books take longer.
- The page count can change after a reflow, even at the same font size, in books with images.
- Links inside the book are not tappable, and contents entries open the start of their document rather than an exact position.
- The reading position is kept in memory only, and there is no option to open a book at a saved position.

**Storage**

- Downloaded books are not saved for offline use. Download them yourself and open them as files.

## Example app

If you'd like to see Paperflip in action before integrating it into your own project, run the [example app](example). It includes the three screens shown above: [PDF](example/lib/features/pdf/pdf_screen.dart), [custom widgets](example/lib/features/custom/custom_screen.dart) and [EPUB](example/lib/features/epub/epub_screen.dart).

```bash
git clone https://github.com/jeryjohn/paperflip.git
cd paperflip/example
flutter pub get
flutter run
```

The PDF and EPUB screens download their sample books, so they need a network connection.

## How it works

Under the hood, PDFs, EPUB content and custom pages are all prepared as Flutter widgets. They share the same rendering engine, `MeshPaperFlip`.

The engine prepares textures from the current page and its neighbours ahead of time. During a turn, the moving page is drawn onto a 3D mesh, with perspective and lighting giving it the look of curling paper. Once the turn is complete, the live widget takes over again. This allows the same engine to work across different content types.

## Contributing

I've been building Paperflip in my spare time, and there is still a lot that can be improved. If you use it in a project, find a bug, or have an idea for making it better, I would love to hear from you.

Bug fixes, tests, documentation improvements and focused features are all welcome. Please take a look at [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

1. For larger features or API changes, [open an issue](https://github.com/jeryjohn/paperflip/issues) to discuss the approach.
2. Create a branch from `main`, using a prefix such as `fix/`, `feat/` or `docs/`.
3. Add tests for behavior changes, and update the documentation when the public API changes.
4. Run the checks:

   ```bash
   dart format --output=none --set-exit-if-changed lib test
   flutter analyze
   bash tool/fetch_books.sh  # sample EPUBs used by some tests
   flutter test
   ```

5. Open a pull request against `main` for maintainer review. Please avoid direct pushes to the main branch.

When reporting a bug, please include your Paperflip and Flutter versions, the device and OS, the content type (PDF, EPUB or custom), and a small reproduction if possible. That makes it much easier to investigate.

If Paperflip is useful to you, feel free to star the repository or share what you've built with it.

## Links

- [Package on pub.dev](https://pub.dev/packages/paperflip)
- [API reference](https://pub.dev/documentation/paperflip/latest/)
- [Source code](https://github.com/jeryjohn/paperflip)
- [Issue tracker](https://github.com/jeryjohn/paperflip/issues)
- [Changelog](CHANGELOG.md)

## License

MIT. See [LICENSE](LICENSE).
