Add the following two lines to `polarion.properties`

```properties
com.polarion.ui.richText.fonts="[My New Font]";
com.polarion.ui.richText.fonts.append=true
```  

with [My New Font] as your new font. This will append the new font at the end of the drop-down in the RTFs. Of course there can be more. Further info you will find in the release notes of Polarion *2013-SR2* (no joke!): (https://blogs.sw.siemens.com/polarion/Polarion-2013-SR2-New-and-Noteworthy/)


Copy the fonts into a new folder inside the fonts folder of the `com.polarion.alm.ui-plugin`. E.g. for Polarion 2410 it is

`/opt/polarion/polarion/plugins/com.polarion.alm.ui_3.24.10/webapp/ria/fonts`

In the CSS configuration of the PDF-Exporter add all font-faces like

```css
@font-face {  
    font-family: "[My New Font]";
    src: url("/polarion/ria/fonts/[foldername of font]/[fontname].ttf");
}
```

There are already examples for "Open Sans"-font. After a restart of Polarion you are done.

Hint: be careful whether your browser is replacing your font. The PDF-Exporter will work anyhow as it is not depending on the client - but it can be confusing. Especially Safari can confuse...