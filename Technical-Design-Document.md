# **Introduction**

_Incremental game_ yang dikenal dengan nama _clicker games_, _clicking games_ (di PC), atau _tap games_ (_mobile_) adalah _video game_ dimana pemain cukup mengklik _mouse_ atau menekan layar _smartphone_ untuk mengumpulkan _gold_.

**1. Purposive & Objective**

_Incremental game_ dapat dimainkan di sela-sela waktu luang pemain. Target utama _game_ ini adalah mengumpulkan _gold_, membuka dan meningkatkan _resources_, serta membuka _achievement_.

**2. Project Scope**

Pada game ini, akan diberikan fitur-fitur berikut:
* _Gold Auto Collection_
* _Resource unlock_
* _Resource uprade_
* _Achievement unlock_

# Technical Overview

**1. Target System Requirements**

Platform/OS: Android 4.1 API 16

RAM: 1 GB

**2. Tools Used**

| Users          | Tools                        | Use              |
|----------------|------------------------------|------------------|
| Prog           | _Unity_                      | ver 2018.3.3f1   |
| Prog           | Android SDK (Android Studio) | ver 2020.3.1.24  |
| Prog           | Firebase                     | ver 8.3.0        |

**3. Engines & Middleware**

Game ini dibuat dengan menggunakan Unity2D game engine.

**4. File Format**

|             |              |                                 |
|-------------|--------------|---------------------------------|
| Assets      | .png         | Image yang digunakan di game    |
| Scripts     | .cs          | Game script                     |

**5. Technical Code**
* Technical Specification

|                          |                |
|--------------------------|----------------|
| Platform                 | Android mobile |
| Programming language     | C#             |

# Technical Feature

**1. _Gold Auto Collection_**

Pada game, _gold_ akan otomatis dikumpulkan setiap detik. Banyaknya _gold_ yang dikumpulkan setiap detik tergantung pada tingkat apa _resource_ yang sudah dicapai. Semakin tinggi _resource_, semakin banyak _gold_ yang bisa dikumpulkan tiap detik.

**2. _Resource unlock_**

Jika pemain telah mengumpulkan sejumlah _gold_, maka pemain bisa membuka _resource_ baru.

**3. _Resource upgrade_**

Setelah mengumpulkan sejumlah _gold_, pemain bisa meningkatkan _resource_ yang ada.

**4. _Achievement unlock_**

Setelah mencapai jumlah _gold_ tertentu dan membuka _resources_, pemain akan bisa _unlock achievement_.

# Technical Design

**1. Class Diagram**

[Class Diagram](https://drive.google.com/file/d/1QmEtbs9y6BPpYkrvBH4pndJX0eBMuC3h/view?usp=sharing)

**2. Activity Diagram**

[Activity Diagram](https://drive.google.com/file/d/1rmIgJHMddulW7MttsD6sqO99xZUTJN5y/view?usp=sharing)

# Administrative Data

**Other**

| Item              | Value                     | Note                                |
|-------------------|---------------------------|-------------------------------------|
| Firebase account  | sekarshasty@gmail.com     | Email yang digunakan untuk firebase |
| Username          | Sekar Ayu                 | username pada firebase              |

# Reusable Codes

**1. Object Pools Module**

-

**2. How To Use**

-

# Other Notes

-

