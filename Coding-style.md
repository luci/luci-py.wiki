## Generally

  * ALL_CAPS_GLOBALS at top.
  * function_name
  * ClassName
  * variable_name
  * +2 space indent, a legacy from Google.
  * 2 empty lines between file level symbols
  * 1 empty line between class methods

## Import statements

  * import modules, not symbols.
  * `from X import Y` statements, then `import X` statements within a single block


Separations:

    <import block of stdlib>
    
    <import block of import sys.path hack, e.g. test_env. Needed for now>
    
    <import block of appengine lib>
    
    <import block of appengine third_party lib, e.g. webapp2, or in third_party/>
    
    <import block of components and other application external libs>
    
    <import block of application libs>
