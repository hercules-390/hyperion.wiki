## Introduction ##

The "Hercules Quality Assurance" Build Scenarios feature is designed to make it easier for Hercules developers to build Hercules using different predefined build settings called "Build Scenarios".  Each predefined Build Scenario is defined in the "HQADEFS.H" header which is automatically #included by the "HQAINC.H" header whenever the "HAVE_HQA_H" macros is defined at build time.

The "HQA_H" header (also #included by the "HQAINC.H" header when "HAVE_HQA_H" is defined at build time) selects which of the predefined HQADEFS.H build scenarios you wish to test (build).  The "HQA.H" header is a header that you, the Hercules developer, must supply.  Hercules does not come with one.

The idea is to be able to quickly and easily build various different "builds" of Hercules (each one using a different set of build options (i.e. each one with a different set of #define OPTION_XXX options defined)) _without_ having to modify the Hercules source code at all.  That is to say, The HQA (Hercules Quality Assurance) feature allows the developer to quickly and easily test different predefined "builds" of Hercules without having to manually modify the Hercules source code.

## How to use HQA ##

To use the HQA feature simply define a "HQA_DIR" environment variable with the value of the directory where your "HAQ.H" header exists and then rebuild Hercules.

To make things easy for you, the Windows and non-Windows versions of Hercules have already been modified to accept new build parameters to easily select whichever HQA Build Scenario you may wish to choose.

On Windows, just pass the "-hqa {directory}" option to makefile.bat.

On non-Windows, prefix your ./configure command with an appropriate HQA_DIR=/path/to/my/hqadir value and the configure script will do the rest.

Your HQA.H header should then select the desired Build Scenario by appropriately #defining HQA_SCENARIO to the proper value. Refer to the HQADEFS.H header for the list of currently defined build scenarios.

When Hercules is built, it checks to see if the HQA_DIR variable is defined and if so, checks further to see whether it contains a file called HQA.H or not.  If both conditions are true, then it defines the HAVE_HQA_H macro which causes the HQAINC.H header to automatically #include your HQA.H header when Hercules is built.

Your HQA.H header then defines "HQA_SCENARIO" to the appropriate value to automatically select the proper build settings (called "Build Scenarios") within the HQADEFS.H header.

## Creating new Build Scenarios ##

If none of the predefined set of Build Scenarios within the HQADEFS.H header suits your needs, then just #define whatever OPTION_XXXX build settings you need within your HQA.H header instead, leaving HQA_SCENARIO undefined or set to 0.

Once your new build settings have been fully tested (not only to _build_ properly but also to _run_ properly too!) you are then strongly encouraged add your new set of build settings to the HQADEFS.H header as a new HQA_SCENARIO Build Scenario so that other developers may use it and/or test with it.

