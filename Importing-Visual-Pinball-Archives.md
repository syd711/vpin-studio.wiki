# Motivation

This article gives a recommendation for table authors on how to name and structure VPin asset in archives so that the VPin Studio is able to import it and extract all assets in it to the desired target directory.

# Assets Types

Below you find a list of all table assets that are supported by the VPin Studio and a correspondig documentation where to put and how to name the files when you want to create a bundle from it.

## .vpx, .fpt, .directb2s, .ini Files

**Naming**: These are the "basic" files you need for a visual pinball table. It is recommended that all of the have the same base name. 
Even if the Studio importer will adjust the names, it is a good practice to align the filenames so that they can be used for a manual import too.

**Location**: Put these files into the root folder of the archive.

## DMDs (FlexDMD, UltraDMD, ...)

**Naming** A lot of tables bring their own DMD media. It is recommended to put these assets into separate folder that is not only named "DMD" but also has a prefix of the DMD type of indicates the table name for the DMD, e.g. **SpongebobDMD**. This is of course something the table author needs to take care of.

**Location**: DMD folders should be put into the root folder of an archive. This way, mix-ups with other DMD assets can be avoided.

## Music Files

## ALT Sound 

## ALT Color

## ROMs

## nvram Files

## Frontend Media Files




