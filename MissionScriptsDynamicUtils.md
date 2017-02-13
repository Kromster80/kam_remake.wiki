####Utils

| Ver<br>sion | Utility function<br>Description | Parameters<br>and types | Returns |
| ------- | --------------- | -------------------- | ------- |
| 7000+ | AbsI<br><sub> Returns absolute value of specified integer</sub> | <sub>aValue: Integer;</sub> | <sub>Integer</sub> |
| 7000+ | AbsS<br><sub> Returns absolute value of specified single number</sub> | <sub>aValue: Single;</sub> | <sub>Single</sub> |
| 7000+ | ArrayElementCount<br><sub> Checks how many times specified string comes in requested array</sub> | <sub>aElement: AnsiString; <br> aArray: array of String;</sub> | <sub>Integer</sub> |
| 7000+ | ArrayElementCountB<br><sub> Checks how many times specified boolean comes in requested array</sub> | <sub>aElement: Boolean; <br> aArray: array of Boolean;</sub> | <sub>Integer</sub> |
| 7000+ | ArrayElementCountI<br><sub> Checks how many times specified integer comes in requested array</sub> | <sub>aElement: Integer; <br> aArray: array of Integer;</sub> | <sub>Integer</sub> |
| 7000+ | ArrayElementCountS<br><sub> Checks how many times specified single comes in requested array</sub> | <sub>aElement: Single; <br> aArray: array of Single;</sub> | <sub>Integer</sub> |
| 7000+ | ArrayHasElement<br><sub> Checks whether requested array has specified string</sub> | <sub>aElement: AnsiString; <br> aArray: array of String;</sub> | <sub>Boolean</sub> |
| 7000+ | ArrayHasElementB<br><sub> Checks whether requested array has specified boolean</sub> | <sub>aElement: Boolean; <br> aArray: array of Boolean;</sub> | <sub>Boolean</sub> |
| 7000+ | ArrayHasElementI<br><sub> Checks whether requested array has specified integer</sub> | <sub>aElement: Integer; <br> aArray: array of Integer;</sub> | <sub>Boolean</sub> |
| 7000+ | ArrayHasElementS<br><sub> Checks whether requested array has specified single number</sub> | <sub>aElement: Single; <br> aArray: array of Single;</sub> | <sub>Boolean</sub> |
| 7000+ | EnsureRangeI<br><sub> Returns the closest to aValue integer that is in interval [aMin..aMax]</sub> | <sub>aValue: Integer; <br> aMin: Integer; <br> aMax: Integer;</sub> | <sub>Integer</sub> |
| 7000+ | EnsureRangeS<br><sub> Returns the closest to aValue single number that is in interval [aMin..aMax]</sub> | <sub>aValue: Single; <br> aMin: Single; <br> aMax: Single;</sub> | <sub>Single</sub> |
| 7000+ | IfThen<br><sub> Checks condition aBool and returns aTrue/aFalse string depending on check result</sub> | <sub>aBool: Boolean; <br> aTrue: AnsiString; <br> aFalse: AnsiString;</sub> | <sub>AnsiString</sub> |
| 7000+ | IfThenI<br><sub> Checks condition aBool and returns aTrue/aFalse integer depending on check result</sub> | <sub>aBool: Boolean; <br> aTrue: Integer; <br> aFalse: Integer;</sub> | <sub>Integer</sub> |
| 7000+ | IfThenS<br><sub> Checks condition aBool and returns aTrue/aFalse single number depending on check result</sub> | <sub>aBool: Boolean; <br> aTrue: Single; <br> aFalse: Single;</sub> | <sub>Single</sub> |
| 7000+ | InAreaI<br><sub> 2D variant of InRange, can be used for unit locs checks</sub> | <sub>aX: Integer; <br> aY: Integer; <br> aXMin: Integer; <br> aYMin: Integer; <br> aXMax: Integer; <br> aYMax: Integer;</sub> | <sub>Boolean</sub> |
| 7000+ | InAreaS<br><sub> 2D variant of InRange</sub> | <sub>aX: Single; <br> aY: Single; <br> aXMin: Single; <br> aYMin: Single; <br> aXMax: Single; <br> aYMax: Single;</sub> | <sub>Boolean</sub> |
| 7000+ | InRangeI<br><sub> Checks whether specified aValue is in interval [aMin..aMax]</sub> | <sub>aValue: Integer; <br> aMin: Integer; <br> aMax: Integer;</sub> | <sub>Boolean</sub> |
| 7000+ | InRangeS<br><sub> Checks whether specified aValue is in interval [aMin..aMax]</sub> | <sub>aValue: Single; <br> aMin: Single; <br> aMax: Single;</sub> | <sub>Boolean</sub> |
| 7000+ | MaxI<br><sub> Returns max number of two specified</sub> | <sub>A: Integer; <br> B: Integer;</sub> | <sub>Integer</sub> |
| 7000+ | MaxInArrayI<br><sub> Returns max number of array elements</sub> | <sub>aArray: array of Integer;</sub> | <sub>Integer</sub> |
| 7000+ | MaxInArrayS<br><sub> Returns max number of array elements</sub> | <sub>aArray: array of Single;</sub> | <sub>Single</sub> |
| 7000+ | MaxS<br><sub> Returns max number of two specified</sub> | <sub>A: Single; <br> B: Single;</sub> | <sub>Single</sub> |
| 7000+ | MinI<br><sub> Returns min number of two specified</sub> | <sub>A: Integer; <br> B: Integer;</sub> | <sub>Integer</sub> |
| 7000+ | MinInArrayI<br><sub> Returns min number of array elements</sub> | <sub>aArray: array of Integer;</sub> | <sub>Integer</sub> |
| 7000+ | MinInArrayS<br><sub> Returns min number of array elements</sub> | <sub>aArray: array of Single;</sub> | <sub>Single</sub> |
| 7000+ | MinS<br><sub> Returns min number of two specified</sub> | <sub>A: Single; <br> B: Single;</sub> | <sub>Single</sub> |
| 7000+ | Power<br><sub>Exponentation, returns base "Base" raised to power "Exponent". F.e. Power(3, 2) = 3^2 = 9</sub> | <sub>Base: Extended; <br> Exponent: Extended;</sub> | <sub>Extended</sub> |
| 7000+ | Sqr<br><sub> Returns A^2 = A*A</sub> | <sub>A: Extended;</sub> | <sub>Extended</sub> |
| 7000+ | SumI<br><sub> Returns sum of the elements of requested array</sub> | <sub>aArray: array of Integer;</sub> | <sub>Integer</sub> |
| 7000+ | SumS<br><sub> Returns sum of the elements of requested array</sub> | <sub>aArray: array of Single;</sub> | <sub>Single</sub> |
| 7000+ | TimeToString<br><sub> Converts game ticks count into string: HH:MM:SS Can be used for scripted timers</sub> | <sub>aTicks: Integer;</sub> | <sub>AnsiString</sub> |
