# Constructor and desctructor

## s_construct
### Synopsis
`String *s_construct(const char *content)`
### Description
Constructs and intializes a String object with **content** string and length. 
### Return Value
Returns a pointer to a String structure. Returns NULL if error.

## s_destroy
### Synopsis
`void s_destroy(String *str)`
### Description
Frees all the memory allocated for String structure.