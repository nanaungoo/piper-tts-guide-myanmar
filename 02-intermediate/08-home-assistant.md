# Module 8: Home Assistant Integration

> Piper TTS ကို Home Assistant တွင် integrate လုပ်ပုံကို ရှင်းလင်းထားပါသည်။

## Overview

Piper သည် Home Assistant အတွက် official TTS integration တစ်ခုဖြစ်ပါသည်။ Smart home voice responses များအတွက် local neural TTS ကို အသုံးပြုနိုင်ပါသည်။

## Installation

### Method 1: Add-on (Recommended)

Home Assistant Add-on store တွင် Piper ကို ရှာဖွေ install လုပ်နိုင်ပါသည်:

1. **Settings** → **Add-ons** → **Add-on Store**
2. "Piper" ကို ရှာပါ
3. **Install** click လုပ်ပါ
4. **Start** click လုပ်ပါ

### Method 2: Manual Setup

```yaml
# configuration.yaml
tts:
  - platform: piper
    host: localhost
    port: 10200
```

## Configuration

### Piper Add-on Configuration

```yaml
# Add-on configuration
en_US-lessac-medium:
  voice: en_US-lessac-medium
  length_scale: 1.0
  noise_scale: 0.667
  noise_w_scale: 0.8
```

### Home Assistant TTS Configuration

```yaml
# configuration.yaml
tts:
  - platform: piper
    host: localhost
    port: 10200
    voice: en_US-lessac-medium
    length_scale: 1.0
    cache: true
    cache_dir: /tmp/tts
    time_memory: 300
```

## Service Calls

### Basic TTS

```yaml
# Service call
service: tts.speak
data:
  entity_id: tts.piper
  message: "Hello, welcome home!"
```

### With Media Player

```yaml
# Media player ဖြင့် play
service: tts.piper_say
data:
  entity_id: media_player.living_room
  message: "The front door has been opened."
```

### Template Messages

```yaml
# Template ဖြင့် dynamic message
service: tts.piper_say
data:
  entity_id: media_player.living_room
  message: >
    The temperature is {{ states('sensor.temperature') }} degrees.
    The humidity is {{ states('sensor.humidity') }} percent.
```

## Automation Examples

### Door Open Alert

```yaml
automation:
  - alias: "Door Open Alert"
    trigger:
      - platform: state
        entity_id: binary_sensor.front_door
        to: "on"
    action:
      - service: tts.piper_say
        data:
          entity_id: media_player.living_room
          message: "The front door has been opened."
```

### Weather Announcement

```yaml
automation:
  - alias: "Morning Weather"
    trigger:
      - platform: time
        at: "07:00:00"
    action:
      - service: tts.piper_say
        data:
          entity_id: media_player.kitchen
          message: >
            Good morning! Today's weather: 
            {{ states('weather.home') }} with a high of 
            {{ state_attr('weather.home', 'temperature') }} degrees.
```

### Timer Notification

```yaml
automation:
  - alias: "Timer Done"
    trigger:
      - platform: event
        event_type: timer.finished
        event_data:
          entity_id: timer.cooking
    action:
      - service: tts.piper_say
        data:
          entity_id: media_player.kitchen
          message: "Your cooking timer has finished!"
```

## Scripts

### Announce Script

```yaml
script:
  announce:
    alias: "Announce Message"
    sequence:
      - service: tts.piper_say
        data:
          entity_id: >
            {{ media_player }}
          message: >
            {{ message }}
```

```yaml
# အသုံးပြုခြင်း
service: script.announce
data:
  media_player: media_player.living_room
  message: "This is an announcement."
```

### Multi-Room Announcement

```yaml
script:
  announce_all:
    alias: "Announce to All Rooms"
    sequence:
      - service: tts.piper_say
        data:
          entity_id: media_player.living_room
          message: "{{ message }}"
      - service: tts.piper_say
        data:
          entity_id: media_player.kitchen
          message: "{{ message }}"
      - service: tts.piper_say
        data:
          entity_id: media_player.bedroom
          message: "{{ message }}"
```

## Voice Selection

### Multiple Voices

```yaml
# configuration.yaml
tts:
  - platform: piper
    host: localhost
    port: 10200
    voice: en_US-lessac-medium
    cache: true

  - platform: piper
    host: localhost
    port: 10200
    voice: de_DE-thorsten-medium
    cache: true
```

### Dynamic Voice Selection

```yaml
script:
  speak_with_voice:
    sequence:
      - service: tts.{{ voice }}_say
        data:
          entity_id: "{{ media_player }}"
          message: "{{ message }}"
```

## Dashboard Integration

### TTS Card

```yaml
# Lovelace card
type: entities
title: Text to Speech
entities:
  - entity: input_text.tts_message
  - entity: input_select.tts_voice
  - type: button
    name: Speak
    action:
      service: tts.{{ states('input_select.tts_voice') }}_say
      data:
        entity_id: media_player.living_room
        message: "{{ states('input_text.tts_message') }}"
```

## Troubleshooting

### Piper Not Starting

```bash
# Add-on logs စစ်ဆေးခြင်း
# Settings → Add-ons → Piper → Logs

# Port conflict check
netstat -tlnp | grep 10200
```

### No Audio Output

```yaml
# Media player စစ်ဆေးခြင်း
service: media_player.play_media
data:
  entity_id: media_player.living_room
  media_content_id: "http://your-tts-url/test.wav"
  media_content_type: music
```

### Slow Response

```yaml
# Cache enable ခြင်း
tts:
  - platform: piper
    cache: true
    cache_dir: /tmp/tts
    time_memory: 300
```

## Network Configuration

### Remote Piper Server

```yaml
# Remote server တွင် Piper run ခြင်း
tts:
  - platform: piper
    host: 192.168.1.100
    port: 10200
```

### Docker Compose

```yaml
version: '3'
services:
  piper:
    image: rhasspy/wyoming-piper
    ports:
      - "10200:10200"
    volumes:
      - ./voices:/voices
    command: --voice en_US-lessac-medium --data-dir /voices
```

## Performance Tips

1. **Cache Enable** - Repeat messages အတွက် cache ဖွင့်ပါ
2. **Local Network** - Piper server ကို local network တွင် ထားပါ
3. **Quality Selection** - Resource-limited devices အတွက် low/medium quality
4. **Preload** - Common messages များကို preload လုပ်ထားပါ

---

**နောက်တစ်ဆင့်**: [Module 9: Source Code မှ Build ခြင်း](../03-advanced/09-building.md)
