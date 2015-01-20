Creating the App from repo:

```{.sh}
TARGET="."
VERSION='1.1.9'

rm -Rf $TARGET/output
mkdir $TARGET/output
ln -s /Applications $TARGET/output/Applications

git clone --depth 1 git@github.com:Przemol/seqplots_osx.git $TARGET/output/SeqPlots.app

rm -Rf $TARGET/SeqPlots_$VERSION.dmg
hdiutil create -srcfolder $TARGET/output -volname "SeqPlots" -fs HFS+ \
-fsargs "-c c=64,a=16,e=16" -format UDZO -imagekey zlib-level=9 $TARGET/SeqPlots_$VERSION.dmg


git clone --depth 1 git@github.com:Przemol/seqplots_osx.git





```

Updating R modules:

```{.sh}
git clone --depth 1 git@github.com:Przemol/seqplots_osx.git


```

Creating the App from repo:

```{.sh}
git clone --depth 1 git@github.com:Przemol/seqplots_osx.git


```
