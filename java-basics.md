## java basics
### units
* 1 _bit_ = 0 or 1
* 1 _byte_ = 8 bits
* [decimal vs binary](https://en.wikipedia.org/wiki/Byte)

| Decimal       | Binary      |
| ------------- |-------------|
| 1 kB (_kilobyte_) = 1000 B | 1 KiB (_kibibyte_) = 1024 B = 2<sup>10</sup> B |
| 1 MB (_megabyte_) = 1000<sup>2</sup> B | 1 MiB (_mebibyte_) = 1024<sup>2</sup> B = 2<sup>20</sup> B |
| 1 GB (_gigaabyte_) = 1000<sup>3</sup> B | 1 GiB (_gibibyte_) = 1024<sup>3</sup> B = 2<sup>30</sup> B |
| 1 TB (_terabyte_) = 1000<sup>4</sup> B | 1 TiB (_tebibyte_) = 1024<sup>4</sup> B = 2<sup>40</sup> B |

### java memory usage
#### references
on the 64-bit architecture a pointer (object reference) takes 8 bytes (on the 32-bit architecture it took only 4 bytes)

#### primitives (typically, dependent on implementation!)
| type  | boolean | byte | char | short | int | float | long | double |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **bytes** | 1       | 1    | 2 (16-bit) | 2 | 4 (32-bit) | 4 | 8 | 8 (64-bit) |

#### arrays
arrays have an overhead of 24 bytes: an `int` array takes 4*N + 24 bytes (with tilde notation `~ 4N bytes`)

#### objects
* object overhead: 16 bytes
* reference: 8 bytes
* instance variables
* inner class or reference: 8 bytes
* padding: each object must use a multiple of 8 bytes

For example, a `Date` object
```java
public class Date {
  private int day;
  private int month;
  private int year;
  ...
}
```
takes 16 bytes (overhead) + 3 * 4 bytes + 4 bytes (padding) = 32 bytes.

a `String` object is even worse, it takes 2*N + 64 bytes
* object overhead: 16 bytes
* inner `char[]`: 2*N + 24 bytes
* reference to the inner `char[]`: 8 bytes
* three inner `int`s (offset, count, hash):  3*4 bytes
* padding: 4 bytes
