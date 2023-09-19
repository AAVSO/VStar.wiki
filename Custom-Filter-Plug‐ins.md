Name: Filter for list of Observers

Type: Custom Filter

Description: A filter tool plugin that will allow the user to enter a group of observer codes so that they can be highlighted. Ideal for showing the contributed observations from a particular club or group of people.

Author: Sara Beck (by slightly modifying the [CustomFilterTest.java](https://www.aavso.org/sites/default/files/vstar-plugins/source_files/CustomFilterTest.java) plugin file by David Benn)

Date of last revision: 2 May 2017

***

Name: SuperWASP file observation reader - [Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/SuperWASPFITSObservationSource.pdf)

Type: Observation Source

Description: This plugin will allow you to import FITS file format data from the [SuperWASP](http://www.superwasp.org/) program into VStar.

Sample Data: [1SWASP+J235014.28%2B512358.8.fits](https://www.aavso.org/sites/default/files/vstar/data/1SWASP%2BJ235014.28%252B512358.8.fits) (233K), [1SWASP+J185717.70-380829.6.fits](https://www.aavso.org/sites/default/files/vstar/data/1SWASP%2BJ185717.70-380829.6.fits) (119K)

Notes: To use this plug-in you must also download [tamfits.jar](https://www.aavso.org/files/vstar-plugins/tamfits.jar) (168K) and place it in your vstar_plugin_libs folder in your home directory. The code was developed using the Topcat FITS library. Updated version includes CCD X, Y, flux, and fluxerr.

Author: David Benn working with Doug Welch

Date of last revision: 21 May 2021