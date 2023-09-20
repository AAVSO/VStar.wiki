Name: AAVSO Upload File (Visual and Extended) Format reader

Description: This plugin will allow you to open files that are either in the "[AAVSO Extended File Format](https://www.aavso.org/aavso-extended-file-format)" or "[AAVSO Visual File Format](https://www.aavso.org/aavso-visual-file-format)". It is hoped that this will be useful to anyone wishing to view, analyze, or check their own data files. It is also the same format as that exported from [VPHOT](https://www.aavso.org/vphot). Please note that this plugin accepts files with dates given in either JD or HJD.

Author: David Benn working with Ken Mogul and Alan Plummer

Date of last revision: April 11, 2020

***

Name: APASS & AAVSOnet epoch photometry observation source plug-ins
[[APASS & AAVSOnet epoch photometry observation source plug-ins](http://www.aavso.org/vstar-members-only-plugins)](http://www.aavso.org/vstar-members-only-plugins) (AAVSO Members-only)

***

Name: ASAS file reader - [Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/ASAS%20Plug-In.pdf)

Description: This plugin allows you to open text files in the format of the [All Sky Automated Survey (ASAS)](http://www.astrouw.edu.pl/asas/?page=main). Data files can be downloaded from the ASAS website or by using the AAVSO's VSX in the following manner:
1.   Search for a star, then click on its name to get details.
1.   Scroll down to the "External Links" section and select "ASAS light curve" from the drop-down list. Click "Go".
1.   Click the "GetData" button to view the data used, then copy and paste that into a text file.

Author: Mark Blackford & David Benn

Date of last revision: 10 April 2020

***

Name: SuperWASP file observation reader - [Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/SuperWASPFITSObservationSource.pdf)

Description: This plugin will allow you to import FITS file format data from the [SuperWASP](http://www.superwasp.org/) program into VStar.

Sample Data: [1SWASP+J235014.28%2B512358.8.fits](https://www.aavso.org/sites/default/files/vstar/data/1SWASP%2BJ235014.28%252B512358.8.fits) (233K), [1SWASP+J185717.70-380829.6.fits](https://www.aavso.org/sites/default/files/vstar/data/1SWASP%2BJ185717.70-380829.6.fits) (119K)

Notes: To use this plug-in you must also download [tamfits.jar](https://www.aavso.org/files/vstar-plugins/tamfits.jar) (168K) and place it in your vstar_plugin_libs folder in your home directory. The code was developed using the Topcat FITS library. Updated version includes CCD X, Y, flux, and fluxerr.

Author: David Benn working with Doug Welch

Date of last revision: 21 May 2021