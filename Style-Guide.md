
<!--

TODO: talk about editorconfig.

Also, consider moving this to its own document on the wiki? It seems too long.

-->

-   We use 4 spaces instead of tabs.
-   Hungarian notation for variable names.

    ```cpp
    float         fValue;               // Local variable
    unsigned char m_ucValue;            // Class member variable
    char          ms_cValue;            // Class static variable
    bool          g_bCrashTwiceAnHour;  // Global variable
    char*         szUsername;           // Zero terminated string
    SString       strUsername;          // String
    CVector       vecPosition;          // 3D Vector
    ```

-   Lower camel case for variable names of types like custom structs and
    enums:

    ```cpp
    SSomeStruct   valueOne;
    ESomeEnum     m_valueTwo;
    ```

-   Function names use UpperCamelCase:

    ```cpp
    void UpperCamelCase()
    ```

-   Functions with no arguments are declared and defined with (), and
    called with ()

    ```cpp
    void MyTest();
    void MyTest() { return; }
    MyTest();
    ```

-   Do not use nested structures without braces:

    ```cpp
    // This is disallowed:
    for (dont)
        for (do)
            for (this)
                ...

    // Either of these are allowed
    if (x) {
        y;
    }

    if (x)
        y;
    ```

-   Put `#pragma once` preprocessor directive next to the copyright
    comment for new header files and the ones you are modifying for the
    pull request. Make sure to remove include guard if you are using
    `#pragma once`:

    ```cpp
    /*****************************************************************************
    \
    *
    *  PROJECT:     Multi Theft Auto
    *  LICENSE:     See LICENSE in the top level directory
    *  FILE:        Client/mods/deathmatch/logic/CClientIFP.h
    *
    *  Multi Theft Auto is available from http://www.multitheftauto.com/
    *
    *****************************************************************************/

    #pragma once
    ```

-   Once you're done writing code, and you're about to create a pull
    request, apply clang formatting:
    -   Download
        [clang-format-r325576.exe](http://prereleases.llvm.org/win-snapshots/clang-format-r325576.exe),
        and move it to **utils** folder.
    -   Download [fnr.zip](http://findandreplace.io/downloads/fnr.zip),
        extract fnr.exe to **utils** folder.
    -   Run `utils/win-apply-clang-format.bat` <!-- TODO: this updates all files. we shouldn't recommend this. -->

-   For anything else, follow the style of the code that already exists.

-   Tip: In Visual Studio go to `Tools -> Options -> Text Editor -> C/C++ -> Formatting -> Spacing`
    and you can configure it to automatically apply the right spacing.
