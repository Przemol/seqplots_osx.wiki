Creating the App from repo:

```{.sh}
TARGET="."
VERSION='1.X.X'

rm -Rf $TARGET/output
mkdir $TARGET/output
ln -s /Applications $TARGET/output/Applications

git clone --depth 1 https://github.com/Przemol/seqplots_osx.git $TARGET/output/SeqPlots.app

VERSION=$(cat $TARGET/output/SeqPlots.app/Contents/Resources/Rbin/Resources/library/seqplots/DESCRIPTION | grep Version | sed -e 's/Version: //g')
rm -Rf $TARGET/SeqPlots_$VERSION.dmg

hdiutil create -srcfolder $TARGET/output -volname "SeqPlots" -fs HFS+ \
-fsargs "-c c=64,a=16,e=16" -format UDZO -imagekey zlib-level=9 $TARGET/SeqPlots_$VERSION.dmg
```

Updating R modules:

```{.sh}
cd seqplots_osx.app/Contents/Resources/
export RHOME=$(pwd)/Rbin/Resources
export R_HOME_DIR=$(pwd)/Rbin/Resources
$RHOME/bin/R
```

```{.r}
if (!require("devtools")) install.packages("devtools")
devtools::install_github('przemol/seqplots', build_vignettes=FALSE)
```

Creating the App from repo:

```{.sh}
git clone --depth 1 git@github.com:Przemol/seqplots_osx.git


```
