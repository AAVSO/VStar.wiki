Name: AAVSO Upload File (Visual and Extended) Format reader

Type: Observation Source

Description: This plugin will allow you to open files that are either in the "[AAVSO Extended File Format](https://www.aavso.org/aavso-extended-file-format)" or "[AAVSO Visual File Format](https://www.aavso.org/aavso-visual-file-format)". It is hoped that this will be useful to anyone wishing to view, analyze, or check their own data files. It is also the same format as that exported from [VPHOT](https://www.aavso.org/vphot). Please note that this plugin accepts files with dates given in either JD or HJD.

Author: David Benn working with Ken Mogul and Alan Plummer

Date of last revision: April 11, 2020

***

Name: APASS & AAVSOnet epoch photometry observation source plug-ins
[[APASS & AAVSOnet epoch photometry observation source plug-ins](http://www.aavso.org/vstar-members-only-plugins)](http://www.aavso.org/vstar-members-only-plugins) (AAVSO Members-only)

***

Name: SuperWASP file observation reader - [Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/SuperWASPFITSObservationSource.pdf)

Type: Observation Source

Description: This plugin will allow you to import FITS file format data from the [SuperWASP](http://www.superwasp.org/) program into VStar.

Sample Data: [1SWASP+J235014.28%2B512358.8.fits](https://www.aavso.org/sites/default/files/vstar/data/1SWASP%2BJ235014.28%252B512358.8.fits) (233K), [1SWASP+J185717.70-380829.6.fits](https://www.aavso.org/sites/default/files/vstar/data/1SWASP%2BJ185717.70-380829.6.fits) (119K)

Notes: To use this plug-in you must also download [tamfits.jar](https://www.aavso.org/files/vstar-plugins/tamfits.jar) (168K) and place it in your vstar_plugin_libs folder in your home directory. The code was developed using the Topcat FITS library. Updated version includes CCD X, Y, flux, and fluxerr.

Author: David Benn working with Doug Welch

Date of last revision: 21 May 2021