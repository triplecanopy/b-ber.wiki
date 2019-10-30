# Remote Hosting

Find instructions below on how to upload b-ber projects to remote hosts. 

## Uploading b-ber projects to a server using FTP

TK

## Hosting b-ber projects on surge.sh

Install the Surge CLI tool 

```
$ npm i --global surge
```

Update the **config.yml** file to point at the Surge domain which will be passed in later. Note that the filenames for the Epub and Mobile builds will be the value of the `identifier` field in **metadata.yml**

```yaml
# config.yml
base_path: /
reader_url: http://b-ber-all-directives-demo.surge.sh
remote_url: http://b-ber-all-directives-demo.surge.sh
downloads:
  - label: Download as Epub
    title: b-ber All Directives Demo
    url: >-
      http://b-ber-all-directives-demo.surge.sh/a16c595e6b08d4d86bf3854b982cd8d6acf74c5a.epub
  - label: Download as Mobi
    title: b-ber All Directives Demo
    url: >-
      http://b-ber-all-directives-demo.surge.sh/a16c595e6b08d4d86bf3854b982cd8d6acf74c5a.mobi
```

Build a reader version of the project, along with any other versions that you'd like to make available to download

```
$ bber build reader epub mobi
```

Copy the assets that you would like to make downloadable to the project-reader directory

```
$ cp *.epub *.mobi ./project-reader
```

Deploy the project using the Surge CLI tool, passing in the desired domain

```
$ surge --domain b-ber-all-directives-demo.surge.sh ./project-reader
```
