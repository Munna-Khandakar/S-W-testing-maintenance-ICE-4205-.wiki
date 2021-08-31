There are several ways to mark a comment block as a detailed description, so that this comment block is parsed by Doxygen and added as a description of the following code item to the documentation. The first and most common one are C style comments with an extra asterisk in the comment start sequence, e.g.:
``` php
/**
 * … text …
 */
int dummy_var;
```
The next alternative is to use the Qt style and add an exclamation mark (!) after the opening sequence of a C-style comment block:
``` php
/*!
 * … text …
 */
void foo(void);
```
A third alternative is to use a block of at least two C++ comment lines, where each line starts with an additional slash or an exclamation mark:
``` php
/// 
/// ... text ... 
///
```
or
``` php
//! 
//! ... text ... 
//!
```
Some people like to make their comment blocks more visible in the documentation. For this purpose you can use the following:
``` php
/********************************************//** 
  * ... text 
  ***********************************************/
```
Note the 2 slashes to end the normal comment block and start a special comment block.
``` php 
/////////////////////////////////////////////////
/// ... text ...
/////////////////////////////////////////////////
```
To structure and fomat the generated documentation, Doxygen provides a large number (> 170) of special commands. All commands in the documentation start with a backslash () or an at-sign (@).

For example
``` php
/**
 * \brief    A brief description in one short sentence.
 */
```

is equivalent to
```php 
/**
 * @brief    A brief description in one short sentence.
 */
 ```
For the brief description there are also several possibilities:

One could use the  `\brief` command with one of the above comment blocks. This command ends at the end of a paragraph, so the detailed description follows after an empty line.
``` php
/** \brief Brief description. 
 * Brief description continued. 
 * 
 * Detailed description starts here. 
 */ 
```
If `JAVADOC_AUTOBRIEF` is set to `YES` in the configuration file, then using JavaDoc style comment blocks will automatically start a brief description which ends at the first dot followed by a space or new line.

``` php
/// Brief description which ends at this dot. Details follow 
/// here
```