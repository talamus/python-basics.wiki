```
.
├── adventure.py                                -- You start from here (calls `main()` from program/main.py)
├── data                                        -- All the game data is in this directory:
│   ├── __init__.py                                 -- Define what we want to export from this package
│   ├── creatures.py                                -- All the creatures (including player)
│   ├── items.py                                    -- All the items
│   └── rooms.py                                    -- All the rooms
├── program                                     -- All the program code is in this directory:
│   ├── __init__.py                                 -- Define what we want to export from this package
│   ├── main.py                                     -- The main program loop
│   ├── parser.py                                   -- Parse user input into sensible structure
│   ├── commands.py                                 -- Individual command functions
│   ├── utils.py                                    -- Helper functions
│   └── classes                                     -- All the object classes are here:
│       ├── noun.py                                     -- Pretty much everything is a Noun
│       └── item.py                                     -- Items
└── tests                                       -- Unit test for different program parts:
    ├── __init__.py                                 -- An empty file that is required for unknown reasons...
    ├── test_utils.py                               -- Test `utils.py` (needs more tests)
    ├── test_noun_constructor.py                    -- Test __init__ function of `Noun` class
    ├── test_noun_compare.py                        -- Test __eq__ function of `Noun` class
    └── _test_noun_complex_constructor.py           -- Future tests for __init__ function of `Noun` class
```