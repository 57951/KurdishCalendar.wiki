# Kurdish Calendar Library Wiki

Welcome to the Kurdish Calendar Library documentation!

## Quick Links

- **[[Getting Started](https://github.com/57951/KurdishCalendar/wiki/Getting-Started)](Getting-Started)** - Installation and basic usage
- **[[Month Names Reference](https://github.com/57951/KurdishCalendar/wiki/Month-Names-Reference)](Month-Names-Reference)** - Complete list of month names in all dialects
- **[[Day Names Reference](https://github.com/57951/KurdishCalendar/wiki/Day-Names-Reference)](Day-Names-Reference)** - Complete list of day names in all dialects
- **[[Date Formatting Guide](https://github.com/57951/KurdishCalendar/wiki/Date-Formatting-Guide)](Date-Formatting-Guide)** - How to format dates in different styles
- **[[Code Examples](https://github.com/57951/KurdishCalendar/wiki/Code-Examples)](Code-Examples)** - Common usage patterns and examples

## Installation

```bash
dotnet add package KurdishCalendar.Core
```

## Quick Example

```csharp
using KurdishCalendar.Core;

// Get today's date in Kurdish calendar
KurdishDate today = KurdishDate.Today;
Console.WriteLine(today.ToString("D", KurdishDialect.SoraniLatin));
// Output: 11 Befranbar 2725

// Convert Gregorian to Kurdish
DateTime gregorian = new DateTime(2025, 1, 1);
KurdishDate kurdishDate = KurdishDate.FromDateTime(gregorian);
```

## Resources

- [[GitHub Repository](https://github.com/57951/KurdishCalendar)](https://github.com/57951/KurdishCalendar)
- [[NuGet Package](https://www.nuget.org/packages/KurdishCalendar.Core/)](https://www.nuget.org/packages/KurdishCalendar.Core/)
- [[API Documentation](https://57951.github.io/KurdishCalendar/)](https://57951.github.io/KurdishCalendar/)
- [[Report Issues](https://github.com/57951/KurdishCalendar/issues)](https://github.com/57951/KurdishCalendar/issues)

## Support

If you find this library useful, please consider:
- ⭐ Starring the repository on GitHub
- 📢 Sharing it with others
- 🐛 Reporting bugs or supplying additional dialects via [[Issues](https://github.com/57951/KurdishCalendar/issues)](https://github.com/57951/KurdishCalendar/issues)