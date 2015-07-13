The new refine module connects to all available instances of GOKb and allows for switching between them. Once you have installed this module it should also auto-update as and when a newer version is available.

To download the latest built release please visit https://gokb.kuali.org/gokb/api/downloadUpdate

### Adding the extension to refine##

To add add gokb extension to refine, either create a link to the extension ( `ln -s <target> <link_name>` ), or move the extension folder to the following dir: `<refine_home>/webapp/extensions/`. 


### Providing API Entry ###

The API url is defined at `gokb/module/MOD-INF/gokb.properties`.
A different URL can be provided by passing a parameter at the refine startup script like:
```sh
./refine -x api.entry="Local,local,http://localhost:8080/gokb/api/"
```

### Building ###

Building the extension requires some of refine libraries. To successfully build, execute the following 
```sh 
cd <openrefine>/webapp/extensions/gokb/>
ant -Drefine.dir="../../../" -Dmain.dir="../../../" -Dbasedir="$(pwd)"
```
This allows the build to make use of some refine files within the refine directory. Trying to build directly within gokb like 
```sh
cd ../refine/extensions/gokb
ant
```
is going to fail.