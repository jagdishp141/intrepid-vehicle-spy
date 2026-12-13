<h1 align="center">Intrepid Vehicle Spy - CAN, LIN and Ethernet Bus Analysis for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3fb950?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Intrepid Vehicle Spy - bus analysis tool, CAN/LIN logging, ECU diagnostics, test automation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Intrepid Vehicle Spy on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download for Windows 10/11</h2>

<p align="center">
  <a href="https://jagdishp141.github.io/intrepid-vehicle-spy/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Intrepid Vehicle Spy

Intrepid Vehicle Spy is a Windows bus analysis and diagnostics application from Intrepid Control Systems. It captures traffic across CAN, LIN, FlexRay and automotive Ethernet, decodes messages against DBC and similar database files, and runs scripted test sequences for bench and vehicle validation work.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| Network hardware | One supported Intrepid interface (neoVI, ValueCAN) | Multiple interfaces for simultaneous multi-network capture |
| Storage | 2 GB free for application and drivers | SSD with 20 GB free for long log sessions |
| Display | 1366 x 768 | 1920 x 1080 dual monitor |

## Recipes

### Recipe 1: Log live CAN traffic to a file
​
Capture a rolling session from a connected bus for later replay.

1. Connect the interface, then open **Setup > Hardware** and confirm the correct channel is listed.
2. Open **Messages > Setup** and load your DBC file so signals decode by name.
3. Click the green **Start** button in the toolbar and watch the **Messages** view populate.
4. Open **Logging > Setup**, pick a `.vslog` destination, and enable logging before stopping the capture.

**Gotcha:** Logging must be enabled before capture starts, otherwise the buffered frames from the first seconds are never written.

### Recipe 2: Transmit a periodic test message

Send a repeating frame to simulate an ECU on a bench harness.

1. Open **Messages > Setup** and select the message to transmit, or create a new one with the **Add** button.
2. In the transmit panel set the data bytes and the period in milliseconds.
3. Enable the message with its checkbox, then press **Start** to begin periodic transmission.
4. Confirm the frame appears in the receive view by watching the message counter increment.

**Gotcha:** A periodic message keeps transmitting after you stop capture, so disable it in the transmit panel before disconnecting the interface.

### Recipe 3: Filter the trace down to one ECU

Isolate traffic from a single node so the rest of the bus noise drops away.

1. In the **Messages** view, right-click the message ID of interest and choose the filter option for that identifier.
2. Open **Display > Filtering** and confirm the rule is active and scoped to the correct channel.
3. Apply a second filter on the source address if the node transmits more than one ID.
4. Clear filters from the same dialog when finished so later sessions show the full bus again.

**Gotcha:** Filters apply to the display only and do not shrink the log file, so a capture taken with filters on still contains every frame.

### Recipe 4: Run a scripted test sequence

Automate a stimulus and response check using Vehicle Spy's script engine.

1. Open **Scripting > Script Editor** and create a new script file.
2. Add an event handler that waits for a target message, then sets a transmit message value in response.
3. Assign the script to the project under **Scripting > Setup** and enable it.
4. Start capture and watch the script log pane for state transitions and errors.

**Gotcha:** Script variables reset when you stop and restart the project, so seed any counters from a startup handler rather than relying on the previous run.

### Recipe 5: Replay a captured log

Feed a saved session back onto the bus for repeatable regression tests.

1. Open **Logging > Playback** and browse to the `.vslog` file from the earlier capture.
2. Choose whether playback drives the bus or only renders into the application views.
3. Set the playback rate and press **Start**, watching timestamps in the trace to confirm pacing.
4. Stop playback and clear the file before loading a new log to avoid channel mismatches.

**Gotcha:** Playback of a log recorded on a different channel mapping drops frames silently, so verify the source channel list in the playback dialog first.

### Recipe 6: Export decoded signals to CSV

Pull a signal-level time series out of a capture for spreadsheet analysis.

1. Open the captured log in the **Messages** view with the matching DBC loaded.
2. Open **File > Export** and choose the CSV export target and the signal columns you need.
3. Set the time range and decimation if the capture spans many hours.
4. Save the file and open it in a spreadsheet to verify one row per sample.

**Gotcha:** Signals only export when the DBC is loaded at export time, otherwise the output contains raw bytes keyed by message ID.
​
## FAQ

### Can Vehicle Spy capture multiple networks at once?

Yes, when the connected interface supports multiple channels. Each channel appears as a separate tab in the trace views, and a single log file can contain all of them with per-channel timestamps.

### Which Intrepid hardware interfaces work with Vehicle Spy?

Vehicle Spy drives the neoVI family and ValueCAN adapters, plus several Ethernet and FlexRay interfaces from the same vendor. The exact supported list depends on the installed driver package and Vehicle Spy version.

### Can I share a project file with another engineer?

Projects save as a bundle that references the DBC files and scripts by path. Copy the whole project folder, including the DBC and script subdirectories, or the recipient will see unresolved references.

### Does Vehicle Spy support user-defined script languages beyond its built-in engine?

Yes. Scripts can be written in the built-in event-driven language, and the platform also exposes interfaces for external automation languages depending on the licensed edition.

## Notes
​
Vehicle Spy, neoVI and ValueCAN are trademarks of Intrepid Control Systems, Inc. Windows is a trademark of Microsoft Corporation. Feature names and dialog labels referenced here follow recent releases and may differ slightly between versions or licensed editions.

<!-- m:08b714f1d6 -->
