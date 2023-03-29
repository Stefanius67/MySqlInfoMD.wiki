## Requirements to use inside of a *SKien-Wiki*

In order to be able to integrate the generated MD files into a SKien wiki, the 
following requirements must be met:

The MD files are rendered to HTML using the "commonmark" library and then dynamically 
wrapped within a DIV element of the parent page. So the HTML (or PHP) page that is 
displayed is not the original Markdown file (and therefore also is not located in the 
actual wiki tree!).

1. internal links  
   In order to be able to resolve the internal links to the detail MD-files, the absolute 
   directory have to be specified. The fixed directory `\wiki` is always the base of a 
   SKien-Wiki!
   > All internal links not start with `http://`or `https://` will be redirected to the 
   > internal dispatcher where the corresponding MD-file is processed.  
   > External links will always e opened in a new wind (`Target="_blank"`)
2. used images  
   > The imgages that are used to mark NULL/NOT NULL fields and Keys (primary, unique, index) 
   > must also be located in a absolute directory witch have to bee specified (usually for the 
   > standard images the dirctory `\wiki\images` is used)