# Font

## Extension
    The custom extension `.paf` stand for: pixel art fonts.
    Paf font file are made of:
        - An hedear with the info about this fonts, fonts with custom characters have in the header a map that tell where to find that character in the file.
        - Deafult characters in a standard order, every characters definition has:
            - Width
            - Height
            - An array of 0 (white) or 1 (black) for every pixel in the character, one array for every dimension.
        After the deafult chacracters there is the custom one.

## Font source
    The tool for creating the font need a folder where there are all .png of the characters, the png need to be named the same as the characters: the png for the char `A` need to be named `A.png`.
    For characters that aren't a valid name for a file you can just name them with their English name: for the char `:` the file will be named `colon.png`.
    If the font add custom char you can add a `CUSTOM` file in the folder, in this file you specify how to andle the custom characters and if you want a custom positioning in the file .paf.
    If the tool doesn't find a `CUSTOM` file and there is some custom char it will treat them as deafult and place them in alfhabethic order at the end of the deafult char.
