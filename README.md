Pavlov TV Minimap Tool

A lightweight browser‑based minimap viewer for Pavlov TV, designed to help players, coaches, and spectators visualize player positions in real time.
This tool supports importing pre‑configured map calibration files and works with the Pavlov TV API.
📦 Installation

    Download or clone the repository.

    Unzip the folder.

    Open minimap.html in any modern web browser (Chrome, Firefox, Edge, etc.).

        No server required — it runs locally.

🔌 Enabling the Pavlov TV API

To allow the minimap to receive live player data, you must enable the Pavlov TV API and set a port.
Windows (Native Pavlov TV)

Edit the file:
Code

%localappdata%\Pavlov\Saved\Config\Windows\GameUserSettings.ini

Add the following line anywhere above the [ScalabilityGroups] section:
Code

PavTVAPIPort=1234

You may choose any port number, but the minimap must use the same port.
Linux (Proton / Steam Play)

If you're running Pavlov TV through Proton, edit:
Code

/Steam/steamapps/compatdata/555160/pfx/drive_c/users/steamuser/AppData/Local/Pavlov/Saved/Config/Windows/GameUserSettings.ini

Add the same line:
Code

PavTVAPIPort=1234

Again, place it above [ScalabilityGroups], but not at the very top of the file.
🔗 Connecting to the API

Once the API port is set:

    Open minimap.html

    The tool will automatically attempt to connect to the Pavlov TV API

    Import your map JSON files or folder

    Player positions will appear on the minimap when Pavlov TV is running

🗺️ Map Files & Calibration

This tool uses JSON map configuration files that define calibration data for player positions.
Each JSON file is paired with a corresponding map image.
Features

    Import individual JSON files

    Import an entire folder of map configurations

    Export your own calibration files for later use

    Includes the full VRML map pool pre‑configured

🛠️ Creating New Maps

You can create your own map calibrations:

    Load a map image

    Adjust calibration settings

    Export the resulting JSON file

    Re‑import it later or share it with others

📁 Included Content

    Pre‑configured VRML map pool

    Example JSON calibration files

    Matching map images

🤝 Contributions

Pull requests, bug reports, and feature suggestions are welcome.
Feel free to open an issue if you run into problems or have ideas for improvements.
