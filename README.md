# Sloti

Split a range into adjacent intervals and add a value to the overlapping part. The end of each interval is exclusive.

```csharp
using Sloti;

var slots = new Slots<int>(0, 10, 4);
slots.ApplySlot(3, 7, 2);
// [0, 3) = 4, [3, 7) = 6, [7, 10) = 4
```

Run `dotnet test Sloti.sln` with the .NET 6 SDK.
