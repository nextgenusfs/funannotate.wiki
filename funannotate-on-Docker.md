I've made this docker image as many people have had problems with dependencies.  This does work, although I find running funannotate through docker to be slower than a native install.  Also, because several software packages that funannotate uses have licenses that restrict distribution, there is not an all-inclusive docker container.  To workaround this, I've created a docker image that contains nearly all of funannotate and a fairly straight forward way to get started which I'll highlight below:

##### 1) Download GeneMark-ES linux 64 bit version and 64 bit key [here](http://exon.gatech.edu/Genemark/license_download.cgi).
##### 2) Get SignalP4.1 for linux 64 from CBS [here](http://www.cbs.dtu.dk/cgi-bin/sw_request?signalp). This is optional but recommended. 
##### 3) Extract both GeneMark and SignalP into the same directory (tar -zxvf should be sufficient or on mac can use archive utility).  This should results in two folders called `signalp-4.1/`and `gm_et_linux_64/` as well as the genemark key `gm_key_64`. You will need to change the install directory in the SignalP script either manually in text editor or with this sed/gsed one-liner:
```
sed -i 's,/usr/cbs/bio/src/signalp-4.1,/home/linuxbrew/data/signalp-4.1,g' signalp-4.1/signalp
```
##### 4) Download the RepBase RepeatMasker Library (academic license only). This step is optional but highly recommended.  You will first need to register with GIRI and then can download from command line like this:
```
wget --user name --password pass \
http://www.girinst.org/server/RepBase/protected/repeatmaskerlibraries/RepBaseRepeatMaskerEdition-20170127.tar.gz
```

##### 5) Move all of your input files for funannotate into this same directory, i.e. genome.fasta, any transcript/protein evidence, PASA/transdecoder models, etc.  Then download/launch the funannotate docker image:
```
docker run -it --rm -v $PWD:/home/linuxbrew/data nextgenusfs/funannotate bash
```
##### 6) You should now be in the Docker container, you just need to activate GeneMark by running:
```
cp gm_key_64 ~/.gm_key
```
If you downloaded the RepeatMasker Libraries, install them like so:
```
tar zxvf RepBaseRepeatMaskerEdition-20170127.tar.gz -C $HOME/.linuxbrew/opt/repeatmasker/libexec

#now re-setup RepeatMasker to build DB
brew postinstall repeatmasker
```
Note you must run these command every time you startup the funannotate docker image or GeneMark will not be activated.

##### 7) You can validate the setup is working by running the following funannotate command and answer `y` to DB location question:
```
funannotate setup -m dep
```
##### 7) You should now be ready to run funannotate.