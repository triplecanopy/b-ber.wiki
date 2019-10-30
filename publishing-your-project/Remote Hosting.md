# Remote Hosting

Find instructions below on how to upload b-ber projects to remote hosts. 

## Uploading b-ber projects to a server using FTP

Install an FTP manager like [FileZilla](https://filezilla-project.org/) if you haven't already. 

Update the **config.yml** file to point at the your domain which will be passed in later. Note that the filenames for the Epub and Mobi builds will be the value of the `identifier` field in **metadata.yml**

```yaml
# config.yml
base_path: /
reader_url: https://example.com
remote_url: https://example.com
downloads:
  - label: Download as Epub
    title: b-ber All Directives Demo
    url: >-
      https://example.com/a16c595e6b08d4d86bf3854b982cd8d6acf74c5a.epub
  - label: Download as Mobi
    title: b-ber All Directives Demo
    url: >-
      https://example.com/a16c595e6b08d4d86bf3854b982cd8d6acf74c5a.mobi
```

Build a reader version of the project, along with any other versions that you'd like to make available to download

```
$ bber build reader epub mobi
```

Open your FTP manager and login to your remote host. 

Navigate to your public folder. Usually this will be called **public_html**. 

Upload the contents of the **project-reader** directory to the public folder. 

Upload the builds that you would like to make available for download to the same folder. 

## Hosting b-ber projects on Surge.sh

[Surge.sh](https://surge.sh/) offers free hosting and the ability to upload files on the command line. 

View the demo [here](http://b-ber-all-directives-demo.surge.sh/).

Install the Surge CLI tool 

```
$ npm i --global surge
```

Update the **config.yml** file to point at the Surge domain which will be passed in later. Note that the filenames for the Epub and Mobi builds will be the value of the `identifier` field in **metadata.yml**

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
