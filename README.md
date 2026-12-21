# DucoBox integration for Home Assistant

[![Open in Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=danielpetrovic&repository=ha-ducobox&category=integration)
[![GitHub Release](https://img.shields.io/github/release/danielpetrovic/ha-ducobox.svg)](https://github.com/danielpetrovic/ha-ducobox/releases)
[![License](https://img.shields.io/github/license/danielpetrovic/ha-ducobox.svg)](LICENSE)

A Home Assistant integration for DucoBox ventilation systems using the Communication Print (0000-4251) local API.

## Features

This integration enables controlling and monitoring DucoBox ventilation systems with Communication Print devices.

- **Automatic device discovery** via Zeroconf/mDNS
- **Improved reliability** - sensors maintain their last state during network timeouts

### Fan entities

- **Ventilation**: Control ventilation with continuous percentage slider (0-100%) and preset modes
  - **Percentage Slider**: Direct flow override control (0-100%)
  - **Preset Modes**: Auto, Manual 1, Manual 2, Manual 3
  - **Override Mode**: When using percentage slider, mode shows as "Override" and preset mode is cleared
  - **Turn On/Off**: Sets to Auto mode when turned on
  - Percentage slider clears any active preset; selecting a preset clears the override

- **Room Node Ventilation** *(all controllable nodes, disabled by default)*: Per-node fan entity for zone-level ventilation control
  - **Percentage Slider**: Direct flow override (0-100%); 0% fully closes the valve
  - **Preset Modes**: Same modes as the main ventilation fan (Auto, Manual 1/2/3, etc.)
  - **Turn On/Off**: Turn on sets the node to Auto; turn off sets override to 0% (fully closed)
  - Disabled by default; enable per device in HA if zone-level control is needed
  - Created for any node that reports `mode` and `ovrl` fields, including VLVCO2, VLVCO2RH, UCCO2, UCRH, and unrecognized (UNKN) device types

### Select entities

- **Bypass Mode**: Select bypass operation mode (Automatic, Closed, Open)

### Switch entities

**Main DucoBox:**
- **Bypass Adaptive**: Enable/disable adaptive bypass control
- **Frost Protection Heater**: Allow frost protection heater *(dual-zone hardware only)*
- **Frost Protection Passive House**: Enable passive house frost protection mode *(dual-zone hardware only)*

**Room Nodes** *(UCCO2, UCRH, VLVCO2, VLVCO2RH nodes)*:
- **Temperature Dependent**: Enable temperature-weighted ventilation demand
- **Humidity Delta**: Enable humidity delta control, UCRH/VLVCO2RH nodes only

### Button entities

- **Reset Filter Timer**: Reset the filter replacement countdown

### Number entities

**Main DucoBox Configuration:**
- **Auto Minimum Flow**: Minimum airflow in auto mode (%)
- **Auto Maximum Flow**: Maximum airflow in auto mode (%)
- **Capacity**: Ventilation system capacity
- **Manual Speed Level 1/2/3**: Configure flow rates for manual speed presets (%)
- **Manual Timeout**: Duration for manual mode before returning to auto (minutes)
- **Comfort Temperature**: Target comfort temperature for bypass control (°C) *(single-zone hardware)*
- **Comfort Temperature Zone 1/2**: Per-zone comfort temperature (°C) *(dual-zone hardware)*
- **Airflow Inlet Pressure Maximum**: Calibration for inlet pressure sensor (PWM) *(single-zone hardware)*
- **Airflow Inlet Pressure Maximum Zone 1/2**: Per-zone inlet pressure calibration (PWM) *(dual-zone hardware)*
- **Airflow Outlet Pressure Maximum**: Calibration for outlet pressure sensor (PWM)
- **Airflow Input Maximum Zone 1/2**: Per-zone input airflow calibration (m³/h) *(dual-zone hardware)*
- **Airflow Output Maximum**: Calibration for maximum airflow output (m³/h)
- **Program Mode Zone 1/2**: Zone program mode settings

**Room Node Configuration** *(UCCO2, UCRH, VLVCO2, VLVCO2RH nodes)*:
- **Temperature Offset**: Calibrate temperature readings (-3.0°C to +3.0°C, 0.1°C steps)
- **CO2 Setpoint**: Target CO2 level for demand-based ventilation (ppm), UCCO2/VLVCO2/VLVCO2RH nodes only
- **Humidity Setpoint**: Target humidity level for demand-based ventilation (%), UCRH/VLVCO2RH nodes only
- **Manual Speed Level 1/2/3**: Configure flow rates for this node's manual speed presets (%)
- **Auto Minimum Flow**: Minimum airflow in auto mode for this node (%), VLV nodes only
- **Auto Maximum Flow**: Maximum airflow in auto mode for this node (%), VLV nodes only
- **Capacity**: Node ventilation capacity, VLV nodes only
- **Manual Timeout**: Duration for manual mode before returning to auto (minutes)
- **Sensor Visualization Level**: Adjust sensor display sensitivity (%)

### Sensor entities

**Main Box Sensors:**
- **Relative Humidity**: Current relative humidity (%)
- **Temperature**: Temperature measured by the box (°C), only created when the box reports a temperature
- **CO2**: CO2 concentration measured by the Box sensor (ppm), only created on boxes with a Box sensor (a box without one reports 0)
- **Airflow Target Level**: Current target flow level (%)
- **Ventilation Mode**: Current ventilation mode (`AUTO`, `MANU`, or `EXTN` for Override)
- **Ventilation State**: Current ventilation state
- **Ventilation State End Time**: Timestamp when current ventilation state will end (hidden when in override mode)
- **Ventilation State Remaining Time**: Remaining time in current ventilation state in seconds (shows 0 when in override mode or expired)

**Energy & Box Information Sensors** *(heat recovery / WtW boxes only)*:

These sensors are only created when the DucoBox reports actual data for them. On MV-only (mechanical ventilation without heat recovery) boxes they will not appear.

- **Outdoor Temperature**: Outdoor air temperature (°C)
- **Supply Temperature**: Supply air temperature (°C)
- **Extract Temperature**: Extract air temperature (°C)
- **Exhaust Temperature**: Exhaust air temperature (°C)
- **Bypass Status**: Current bypass status (%)
- **Filter Remaining Time**: Days until filter replacement needed
- **Supply Fan Speed**: Supply fan speed (RPM)
- **Supply Fan PWM**: Supply fan PWM percentage (%)
- **Exhaust Fan Speed**: Exhaust fan speed (RPM)
- **Exhaust Fan PWM**: Exhaust fan PWM percentage (%)
- **Frost Protection Heater Level**: Real-time preheater output level (%) *(only on boxes with a preheater module)*
- **Frost Protection Pressure Reduction**: Pressure disbalance frost protection level (%) *(only on boxes without a preheater)*

**Room Node Sensors** (automatically discovered):

Each room is created as a **separate device** with its own sensors:
- **Temperature**: Temperature sensor for each room (°C)
- **CO2**: CO2 concentration for each room (ppm)
- **Relative Humidity**: Relative humidity for each room (%), when available on RH sensors
- **Target Airflow**: Target flow level for this node (%), when reported by the node
- **Actual Airflow**: Actual current flow level for this node (%), when reported by the node
- **Sensor Demand**: Current ventilation demand from the node sensor (%), when reported by the node
- **Override Level**: Active override level for this node (%), shows as unknown when no override is active
- **Signal Strength**: RSSI signal strength (dBm), RF/wireless sensors only (disabled by default)
- **Communication Errors**: Total communication errors, diagnostic sensor (disabled by default)

Room devices are automatically discovered and created based on the **Location** field configured for each node in your DucoBox Communication Print device. Sensors are created for any node that reports data, supporting all node types.

## Requirements

- Home Assistant 2025.10.1 or newer
- A DucoBox ventilation system with Communication Print (0000-4251)
- Local network access to your device

## Compatibility

### Tested configuration
This integration has been tested and verified to work with:
- DucoBox Energy with Communication Print (0000-4251)

### Supported DucoBox models

This integration works with DucoBox models equipped with Communication Print (0000-4251), including:
- DucoBox Silent Connect
- DucoBox Focus
- DucoBox Energy Comfort (Plus)
- DucoBox Energy Sky
- DucoBox Energy Premium

**Note:** This is a fork focused on Communication Print hardware. For Connectivity Board 2.0 support, see the [upstream repository](https://github.com/degeens/ha-ducobox).

If you experience issues, please [create a GitHub issue](https://github.com/danielpetrovic/ha-ducobox/issues/new).

## Installation

### Method 1: Marketplace (Recommended)

The integration is available in the Home Assistant Marketplace:

1. Go to **Settings** → **Marketplace**
2. Search for "DucoBox"
3. Click **Download**

> [!NOTE]
> On Home Assistant 2026.10 and older, open HACS, go to Integrations, search for "DucoBox", click Download, and restart Home Assistant.

### Method 2: Marketplace Custom Repository (Alternative)

For development versions or testing pre-release features:

1. Go to **Settings** → **Marketplace**
2. Click the three dots in the top right corner
3. Select "Custom repositories"
4. Add this repository URL: `https://github.com/danielpetrovic/ha-ducobox`
5. Select "Integration" as the category
6. Click "Add"
7. Search for "DucoBox" and install it

### Method 3: Manual Installation

**Option A: Download Release (Recommended)**

1. Download the latest release from the [releases page](https://github.com/danielpetrovic/ha-ducobox/releases)
2. Extract the `custom_components/ducobox` folder to your Home Assistant `custom_components` directory
3. Restart Home Assistant

**Option B: Git Clone (For Developers)**

1. Clone the repository to your preferred location:
   ```bash
   cd /share/github
   git clone https://github.com/danielpetrovic/ha-ducobox.git
   ```
2. Create a symlink from the integration to your Home Assistant `custom_components` directory:
   ```bash
   ln -s /share/github/ha-ducobox/custom_components/ducobox /config/custom_components/ducobox
   ```
3. Restart Home Assistant

This approach allows you to maintain the repository separately and easily pull updates while keeping the integration available to Home Assistant.

## Configuration

### Option 1: Automatic discovery (recommended)

The integration supports automatic discovery via Zeroconf/mDNS:

1. Make sure your DucoBox device is on the same network as Home Assistant
2. Go to **Settings** → **Devices & Services**
3. Look for a **"DucoBox discovered"** notification
4. Click **Configure** and confirm the device

### Option 2: Manual setup

If automatic discovery doesn't work or you prefer manual setup:

1. Go to **Settings** → **Devices & Services**
2. Click **+ Add Integration**
3. Search for **DucoBox**
4. Enter the IP address or hostname of your DucoBox device
5. Click **Submit**

The integration will detect your Communication Print device and set it up automatically.

> [!NOTE]
> Individual room nodes are automatically discovered and created based on the **Location** field configured for each node in your DucoBox Communication Print device. If no Location is set, the node will not be created.

### Device Structure

The integration creates devices in the following structure:
- **Main DucoBox Device**: Contains ventilation control (fan/select) and all box sensors
- **Room Devices** (one per room): Each room sensor node becomes its own device
  - Device names come from the Location field in Communication Print node configuration
  - Example: A node with Location "Living Room" creates a "Living Room" device with "Temperature" and "CO2" sensors
  - **VLVCO2/VLVCO2RH valve nodes** additionally get a **fan entity** for independent per-valve control and target/actual airflow sensors

All room devices are linked to the main DucoBox device via the `via_device` relationship.

## Version History

See [Releases](https://github.com/danielpetrovic/ha-ducobox/releases) for detailed changelog and version history.
