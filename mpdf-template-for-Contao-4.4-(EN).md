# contao-mpdf-template-bundle

**With the mpdf-template extension, you can style the PDF output in the article (syndication) with a PDF template file. Uses the mPDF library**


With the extension mpdf-template, a saved PDF file can be used as a layout template for the PDF output. The template must be in **PDF Specification 1.4** format. The template can contain one or more pages that are copied to the output in order of sequence. If more pages are printed than there are in the PDF template, the last page is repeated until the end of the output.


### Installation
Simply install the extension with the **Contao Manager** or on the command line with the **Composer**:

`composer require do-while/contao-mpdf-template-bundle`



### Settings
The settings are made in the "Website root" and apply to all pages below this starting point. This makes it possible to use different PDF layouts depending on language or domain. Depending on the layout, you can set the margins of the text output so that the header or footer of the template is not overwritten by the articles.


### HTML/CSS Support
The HTML and CSS support of mPDF is limited in some respects. More detailed information can be found in the [mPDF documentation](https://mpdf.github.io/css-stylesheets/introduction.html)


### Add output CSS
For the output, the extension integrates its own CSS file into /files/mpdf.css, which can also be deactivated in the settings. You might have to try using the CSS statements, because not all nuances are supported by mPDF.


___
Softleister - 2018-02-18

The extension is based on the mPDF module, see (https://github.com/mpdf/mpdf)<br>
and based on the FPDI module developed by Setasign - Jan Slabon (https://github.com/setasign)