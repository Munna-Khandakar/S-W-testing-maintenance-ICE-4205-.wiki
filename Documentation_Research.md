`Doxygen` is the de facto standard tool for generating documentation from annotated C++ sources, but it also supports other popular programming languages such as C, Objective-C, C#, `PHP`, Java, Python, IDL (Corba, Microsoft, and UNO/OpenOffice flavors), Fortran, VHDL and to some extent D.

## Installation Process:
The [guide-link](https://www.doxygen.nl/manual/install.html) contains the official manual to install `Doxygen`. If anyone needs to check Youtube then this [guide-link](https://www.youtube.com/watch?v=mgVgZjaeNkw) might be helpful. 

## Doxygen usage
`Doxygen` is a command line based utility. Calling doxygen with the --help option at the command line will give you a brief description of the usage of the program. If anyone face trouble, then he/she can visit [Getting started](https://www.doxygen.nl/manual/starting.html)

## Screenshots
after installing doxygen, you'll see the following window and set up the input fields as per the screenshot.

![Screenshot 01](https://github.com/Munna-Khandakar/S-W-testing-maintenance-ICE-4205-/blob/main/1.png)

After that, just run and show the response as any format you want. In this case, we show as HTML output.

![Screenshot 02](https://github.com/Munna-Khandakar/S-W-testing-maintenance-ICE-4205-/blob/main/2.png)

after that, you will find your documentation as follows:

![Screenshot 03](https://github.com/Munna-Khandakar/S-W-testing-maintenance-ICE-4205-/blob/main/3.png)

Here you can find all the classes and it's hierarchy as follows.

![Screenshot 04](https://github.com/Munna-Khandakar/S-W-testing-maintenance-ICE-4205-/blob/main/4.png)

you can also view it in graphical form. 

![Screenshot 05](https://github.com/Munna-Khandakar/S-W-testing-maintenance-ICE-4205-/blob/main/5.png)

## Some Basic Syntax 
There are several ways to mark a comment block as a detailed description, so that this comment block is parsed by `Doxygen` and added as a description of the following code item to the documentation. The first and most common one are PHP style comments with an extra asterisk in the comment start sequence, e.g.:
``` php
/**
 * … text …
 */
int dummy_var;
```
The next alternative is to use the Qt style and add an exclamation mark (!) after the opening sequence of a PHP-style comment block:
``` php
/*!
 * … text …
 */
void foo(void);
```
A third alternative is to use a block of at least two PHP comment lines, where each line starts with an additional slash or an exclamation mark:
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
And finally here an example for a full documentation of a function with doxygen:
``` php
/**
 * \brief   The function bar. 
 *
 * \details This function does something which is doing nothing. So this text
 *          is totally senseless and you really do not need to read this,
 *          because this text is basically saying nothing.
 *
 * \note    This text shall only show you, how such a \"note\" section
 *          is looking. There is nothing which really needs your notice,
 *          so you do not really need to read this section.
 *
 * \param[in]     a    Description of parameter a.
 * \param[out]    b    Description of the parameter b.
 * \param[in,out] c    Description of the parameter c.
 *
 * \return        The error return code of the function.
 *
 * \retval        ERR_SUCCESS    The function is successfully executed
 * \retval        ERR_FAILURE    An error occurred
 */

errcode_t bar(int a, int b, int c)
{    
    /** More detailed description inside the code */
}
```