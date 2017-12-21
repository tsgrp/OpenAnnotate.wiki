As for debugging the font issue follow these steps:

1) Download the PDF seeing font issues onto the server running OpenAnnotate.

2) Run the following command:

`gswin64c -sDEVICE=png16m -o out%d.png <NAME_OF_PDF>.pdf`

or, for a Linux / Unix server :

`gs -sDEVICE=png16m -o out%d.png <NAME_OF_PDF>.pdf`

Expected output looks something like this :

![](https://i.imgur.com/MAWqnBs.png)

3) In the output note any instances of the message `"Can't find CID font <FONT_NAME>"`.  Keep a list of all problematic `<FONT_NAME>`'s .  Each of these is a font that is not properly embedded into the PDF, typically the fault of the PDF creator.


4) Next, we are able to compensate for this error in the PDF, by adding additional configuration to Ghostscript to Substitute the correct font, (`Calibri` in our example case) for the font that PDF was supposed to embed.  We do this by editing the `cidfmap` file in the Ghostscript installation, adding that last line shown.  Note that this file may not be generated, depending on how Ghostscript was installed.  The suggested workaround is to simply re-install Ghostscript, and ensure that "Generate CIDFMAP for fonts" option is checked.

![](https://i.imgur.com/yHXLAa6.png)

![](https://i.imgur.com/YZvRLoA.png)

5) Ensure that the every `<FONT_NAME>` from step 3 exists on the server.

6) Edit the `cidfmap` adding one substitution entry for every `<FONT_NAME>` from step 3.  The highlighted portion shows an example substitution entry for the font Calibri.  Ensure that the file path in your substitution entry matches the location of that font on your server running OpenAnnotate.  Note that substitution entries for `.ttf` and `.ttc`  fonts will appear slightly differently.