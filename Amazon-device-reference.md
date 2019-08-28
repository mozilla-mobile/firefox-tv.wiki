## Official resources
- [Device specifications](https://developer.amazon.com/docs/fire-tv/device-specifications.html)
- [Identifying Amazon devices (in code)](https://developer.amazon.com/docs/fire-tv/identify-amazon-fire-tv-devices.html) 

## Unofficial quick reference
(internal only) For how many of each device use Firefox, see https://sql.telemetry.mozilla.org/queries/52548#table

> - Fire OS 5: Based on Android 5.1 (Lollipop, API level 22)
> - Fire OS 6: Based on Android 7.1 (Nougat, API level 25)

Each product line is represented in a separate table.

### Premium (4K + Echo)
| Device name     | Device code | OS version |
| --------------- |:-----------:|:----------:|
| [Cube]          | `AFTA`      | 6          |

### Mid-range (4K)
| Device name     | Device code | OS version |
| --------------- |:-----------:|:----------:|
| [Stick 4K]      | `AFTMM`     | 6          |
| [TV Gen 3 (4K)] | `AFTN`      | 6          |
| [TV Gen 2]      | `AFTS`      | 5          |
| [TV Gen 1]      | `AFTB`      | 5          |

- TV Gen 3 (4K) may also be known as "pendant" or "diamond" because the device is shaped like one.
- TV Gen 2 also supports 4K; Gen 1 does not

### Budget
| Device name     | Device code | OS version |
| --------------- |:-----------:|:----------:|
| [Stick Gen 2]   | `AFTT`      | 5          |
| [Stick Gen 1]   | `AFTM`      | 5          |

There is also the [Fire TV Stick (Basic Edition)][basic], which is roughly the Fire Stick Gen 2 repackaged for global audiences without the Alexa voice remote. It shares the `AFTT` device code.

### Embedded into TVs
| Device name     | Device code | OS version |
| --------------- |:-----------:|:----------:|
| [Toshiba 4K TV] | `AFTKMST12` | 6          |
| [Toshiba HD TV] | `AFTBAMR311`| 6          |
| [Element 4K TV] | `AFTRS`     | 5          |
| [Insignia 4K TV]| `AFTJMST12` | 6          |
| [Insignia HD TV]| `AFTEAMR311`| 6          |

*Why have a quick reference? The official documentation puts each device on a separate page which makes quick comparisons difficult.*

[Stick 4K]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftvstick4kgen1
[Cube]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftvcube
[TV Gen 3 (4K)]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftvgen3
[TV Gen 2]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftvgen2
[TV Gen 1]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftvgen1
[Stick Gen 2]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftvstickgen2
[Stick Gen 1]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftvstickgen1
[Toshiba 4K TV]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftveditiontoshiba4k
[Toshiba HD TV]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftveditiontoshibahd
[Element 4K TV]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftveditionelement
[basic]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftvstickbasicedition
[Insignia 4K TV]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftveditioninsignia4k
[Insignia HD TV]: https://developer.amazon.com/docs/fire-tv/device-specifications.html?v=ftveditioninsigniahd