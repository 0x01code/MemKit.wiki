Welcome to the MemKit wiki!

# Get Started
```python
from memkit import memory

mem = memory('ac_client.exe')
```

## Get Module
```python
module = mem.get_module('ac_client.exe')
```

## Find Chain
```python
address = mem.find_chain(address, [0xEC])
```

## Read memory
types: i8, u8, i16, u16, f32, i32, u32, f64, i64, u64, str

read integer 4 bytes
```python
data = mem.read(address, 'i32')
```

read string
```python
data = mem.read(address, 'str')
```

## Write memory
```python
mem.write(address, 1337)
```

## Patch binary
```python
mem.patch(address, b'\xFF\x08')
```

## Nop binary
```python
mem.nop(address, 2)
```

## Pattern scan
```python
address = mem.pattern_scan(module, 'FF 08 8D 44 ?? 1C 50')
mem.patch(address, b'\xFF\x00')
```
