# Setters

## s_set
### SYNOPSIS
``
void s_set(String *str, void *newContent, S_TYPE type)
``
### DESCRIPTION
The s_set() function edits the content of the **str** String pointer from **newContent**. **newContent** can either be a char pointer or a String pointer, depending on the value of **type**.
s_set() does nothing if newContent is NULL.

## s_upper
### SYNOPSIS
``
void s_upper(String *str)
``
### DESCRIPTION
Upper case the content of **str**.

## s_lower
### SYNOPSIS
``
void s_lower(String *str)
``
### DESCRIPTION
Lower case the content of **str**.

## s_reverse
### SYNOPSIS
``
void s_reverse(String *str)
``
### DESCRIPTION
Reverses the content of **str**.