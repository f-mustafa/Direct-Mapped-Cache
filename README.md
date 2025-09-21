Direct-Mapped Cache in Logisim


LIVE DEMO: https://drive.google.com/file/d/1o_jNJVOucT7FXhOXZ15mNnGxOkF3ZfeD/view?usp=sharing


This project is an implementation of an 8-entry direct-mapped cache built in Logisim Evolution. It simulates how a cache interacts with RAM, handles cache hits and misses, and manages valid and dirty bits.

Features
- 8-entry direct-mapped cache with tag, valid, and dirty bits
- Read operation:
    - On a cache hit, data is returned from the cache
    - On a cache miss, data is fetched from RAM, the cache is updated, and the valid bit is set
- Write operation:
    - On a cache hit, data is updated in the cache and the dirty bit is set
    - On a cache miss, no changes are made
- RAM integration with provided contents file
- Clock-controlled registers for state updates

Files
- Cache.circ – Logisim circuit file
- RAM_CONTENTS – RAM initialization file

How it works
1. CPU provides an 8-bit address and optional 8-bit data
2. Address is split into tag and entry bits
3. Tag comparison determines hit or miss    
    - Hit: return cached data
    - Miss: fetch from RAM, update cache, set valid bit
4. Write hits update cache data and set dirty bit

Example behavior
- Address 11110000 (read): miss, fetch from RAM, cache updated
- Address 01001111 (read): miss, fetch from RAM, cache updated
- Address 11110000 (write 10101010): hit, cache updated, dirty bit set
- Address 01001111 (write 11001100): hit, cache updated, dirty bit set

Learning outcomes
- Understood cache memory and CPU memory hierarchy
- Implemented hit/miss detection logic with comparators
- Worked with valid and dirty bits in cache design
- Gained experience building digital systems in Logisim Evolution