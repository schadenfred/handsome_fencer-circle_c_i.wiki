First, check to make sure you have ruby installed: 

```
$ ruby -v
ruby 2.5.1p57 (2018-03-29 revision 63029) [x86_64-linux]
```

...then install the HFCI gem:

```
$ gem install handsome_fencer-circle_c_i 
```

...once you can do:

```
$ handsome_fencer-circle_c_i 
``` 

...and see output similar to:

```
$ handsome_fencer-circle_c_i 
Commands:
  handsome_fencer-circle_c_i dockerize       # This will generate files neces...
  handsome_fencer-circle_c_i expose          # expose .env files inside .circ...
  handsome_fencer-circle_c_i generate_key    # (Re)generate a key for each en...
  handsome_fencer-circle_c_i help [COMMAND]  # Describe available commands or...
  handsome_fencer-circle_c_i obfuscate       # obfuscate .env files inside
```

You should be good to go.
 