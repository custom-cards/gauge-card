# Gauge card

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=custom-cards&repository=gauge-card&category=plugin)

<!-- ha-marketplace:exclude-start -->

## Installation

Since Home Assistant 2026.11, HACS ships with Home Assistant as the **Marketplace** (Settings > Marketplace). It installs the card and registers the dashboard resource for you.

1. Open **Settings** > **Marketplace** (or HACS on an older version).
2. Search for **gauge-card** and select it.
3. Select **Download**, then reload your browser.

### Manual

1. Download `gauge-card.js` from the latest release.
2. Copy it to `<config>/www/gauge-card.js`.
3. Add a resource entry in your dashboard settings:

```yaml
resources:
  - url: /local/gauge-card.js
    type: module
```

<!-- ha-marketplace:exclude-end -->

**Please read ISSUE.md for the change i made to the code**

[ISSUE.md](ISSUE.md)

A simple gauge implemented in CSS based on https://github.com/JohnrBell/Gauge_CSS.

![gauge-card](https://user-images.githubusercontent.com/7738048/42317998-73070c5e-8056-11e8-8621-49c61b5b7be5.gif)

![bedroom-temperature](https://user-images.githubusercontent.com/7738048/42344596-806b4a82-80a5-11e8-8e92-9077ad749dfe.gif)


**Options**

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| type | string | **Required** | `custom:gauge-card`
| title | string | optional | Name to display on card
| measurement | string | optional | If not set, uses the unit_of_measurement on the entity
| entity | string | **Required** | `sensor.my_temperature`
| attribute | string | optional | If set, this attribute of the entity is used, instead of its state
| min | number | 0 | Minimum value for graph
| max | number | 100 | Maximum value for graph
| scale | string | '50px' | Base value for graph visual size
| severity | object | optional | Severity object. See below

Severity object

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| red | number | **Required** | Value from which to start red color
| green | number | **Required** | Value from which to start green color
| amber | number | **Required** | Value from which to start amber color

**Example**

Using two with stack
```yaml
- type: horizontal-stack
  cards:
    - type: custom:gauge-card
      title: Temperature
      entity: sensor.random_temperature
      min: -20
      max: 35
    - type: custom:gauge-card
      title: Oil
      entity: sensor.my_oil_sensor
      severity:
        red: 50
        green: 0
        amber: 40
```

Simple one
```yaml
- type: custom:gauge-card
  entity: sensor.my_oil_sensor
  scale: 100px
```

Using an attribute
```yaml
- type: custom:gauge-card
  entity: climate.living_room
  attribute: current_temperature
```

Using an attribute with dot notation
```yaml
- type: custom:gauge-card
  entity: climate.living_room.current_temperature
```

## Credits
- [@ciotlosm](https://github.com/ciotlosm)
- [@isabellaalstrom](https://github.com/isabellaalstrom)
