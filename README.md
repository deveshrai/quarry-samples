# Quarry samples

Small, complete apps made with Qt 6, for you to open, change and build your own from. They come with
[Quarry](https://github.com/deveshrai/qt-android-fullport), the Qt IDE that runs on Android, and
they build in desktop Qt too.

There are 21 apps. 14 of them exist twice, once in Qt Quick (QML) and once in Qt Widgets, with the
same features and design. That makes 35 projects, and more will follow.

![The apps that exist in both: Qt Quick on the left, Qt Widgets on the right](docs/widgets-twins.png)

## The samples

| App | Qt Quick | Qt Widgets | What it is |
|---|---|---|---|
| Assistant | [Assistant](Assistant) | [AssistantWidgets](AssistantWidgets) | A chat assistant that runs on the device, with llama.cpp |
| Barista | [Barista](Barista) | [BaristaWidgets](BaristaWidgets) | The touch panel of an espresso machine |
| Expense Tracker | | [ExpenseTracker](ExpenseTracker) | Personal finance by month |
| Graphing Calculator | [GraphingCalculator](GraphingCalculator) | [GraphingCalculatorWidgets](GraphingCalculatorWidgets) | A scientific calculator with a 2D graph and a 3D surface |
| IoT Dashboard | [IotDashboard](IotDashboard) | [IotDashboardWidgets](IotDashboardWidgets) | Live tiles for sensors behind an MQTT broker |
| JS Pad | | [JsPad](JsPad) | A small JavaScript editor with a console that runs your code |
| Manual Samples | | [ManualSamples](ManualSamples) | Short examples of threads, painting, tables, dialogs and more, each beside its code |
| Music Player | [MusicPlayer](MusicPlayer) | [MusicPlayerWidgets](MusicPlayerWidgets) | Albums, songs and podcasts |
| Notes Vault | | [NotesVault](NotesVault) | Notes in a folder of plain Markdown files |
| Nozzle Designer | [NozzleDesigner](NozzleDesigner) | [NozzleDesignerWidgets](NozzleDesignerWidgets) | A rocket nozzle from a few numbers, exported for CAD |
| Nutrition | [Nutrition](Nutrition) | [NutritionWidgets](NutritionWidgets) | A food diary you write in plain words |
| Photo Organizer | [PhotoOrganizer](PhotoOrganizer) | [PhotoOrganizerWidgets](PhotoOrganizerWidgets) | Your photos by month, albums and duplicates |
| Point Cloud Studio | [PointCloud](PointCloud) | [PointCloudWidgets](PointCloudWidgets) | 3D scans turned into meshes to print |
| Pop Stencil | [PopStencil](PopStencil) | [PopStencilWidgets](PopStencilWidgets) | A photo into pop art and stencils |
| Stock Dashboard | [StockDashboard](StockDashboard) | [StockDashboardWidgets](StockDashboardWidgets) | A watchlist with live prices and charts |
| Stock Viewer | | [StockViewer](StockViewer) | One ticker's price, chart and company |
| Team Kanban | [TeamKanban](TeamKanban) | [TeamKanbanWidgets](TeamKanbanWidgets) | Boards of cards you drag between columns |
| Time & Invoices | | [TimeInvoices](TimeInvoices) | Hours tracked, invoiced and sent as PDFs |
| Track Explorer | [TrackExplorer](TrackExplorer) | [TrackExplorerWidgets](TrackExplorerWidgets) | Runs and hikes on a map and in 3D |
| Weather | [Weather](Weather) | [WeatherWidgets](WeatherWidgets) | Forecasts, warnings, radar and history |
| Word Counter | | [WordCounter](WordCounter) | Counts words as you type: the smallest one, to start with |

[docs/WIDGETS-TWINS.md](docs/WIDGETS-TWINS.md) compares the pairs: what each toolkit makes easy, and
what it takes to do the rest.

## Using them

**In Quarry** they are already in your projects folder. *File › Fresh Copy of a Sample…* gives you
another copy of any of them.

**On a computer,** open a sample's `CMakeLists.txt` in Qt Creator. The Widgets samples need Qt 6.5 or
later and have a `.pro` file for qmake as well. For the Qt Quick ones take 6.9 or later, though many
work from 6.5.

Each folder stands alone, so you can copy just the one you want.

## Adding a sample

Every folder here with a `CMakeLists.txt` in it is a sample. Quarry's packaging script gets the
newest commit of this repository, so what is on `main` is in the next Quarry.

- **It stands alone.** Nothing is shared between folders.
- **It fits every screen**, from a phone to a desktop window that is being resized, with touch, mouse
  and keyboard.
- **It has** a `README.md`, a `LICENSE.txt` and an icon.
- **It builds** in Quarry and in desktop Qt.
- **Anything by someone else** has its license beside it and an entry in `REUSE.toml`. `reuse lint`
  tells you if something is missing. No GPL code, so that people can use the samples in any app.
- **Its folder keeps its name.** Quarry knows a sample by it, and updates the copies people have not
  changed.

Sign your commits off with `git commit -s`. That says you wrote the change, or may pass it on under
this license (the [Developer Certificate of Origin](https://developercertificate.org)).

## License

[MIT](LICENSES/MIT.txt) or [Apache-2.0](LICENSES/Apache-2.0.txt), whichever you like: use the code in
your own apps, open or closed. A few parts by others have their own licenses, all as permissive:
llama.cpp and ggml (MIT), Lucide's icons (ISC and MIT), JetBrains Mono (OFL) and a picture from Qt's
examples (BSD). Each sample's `LICENSE.txt` names what it has.

An app you pass on also contains Qt's libraries, so follow the
[LGPL](https://doc.qt.io/qt-6/lgpl.html) for those.

Many of these apps began as samples of [PeroxIDE](https://github.com/deveshrai/perox-tools), in Rust.
Up to version 0.2.a7 of Quarry they were kept in its repository; their history moved here with them.
