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

## Hosting b-ber projects as Dat archives on Hashbase.io

View the demo <a href="dat://b-ber-all-directives-demo.hashbase.io">here</a> (requires [Beaker Browser](https://beakerbrowser.com/)).

Open Beaker Browser and select **Website** from the **Create New** option in the menu. 

Navigate to the **Settings** tab and click **Set local folder**. 

Choose the local folder and click **Set directory**.

Update the **config.yml** file to point to the URI of your Dat project. Note that the filenames for the Epub and Mobi builds will be the value of the `identifier` field in **metadata.yml**

```yaml
# config.yml
base_url: /
base_path: /
reader_url: dat://d557868647d5332c484ff1f49399b17ab5b66ad8d9dd7b02d7c2204c198c84a1/
remote_url: dat://d557868647d5332c484ff1f49399b17ab5b66ad8d9dd7b02d7c2204c198c84a1/
downloads:
  - label: Download as Epub
    title: b-ber All Directives Demo
    url: >-
      dat://d557868647d5332c484ff1f49399b17ab5b66ad8d9dd7b02d7c2204c198c84a1/a16c595e6b08d4d86bf3854b982cd8d6acf74c5a.epub
  - label: Download as Mobi
    title: b-ber All Directives Demo
    url: >-
      dat://d557868647d5332c484ff1f49399b17ab5b66ad8d9dd7b02d7c2204c198c84a1/a16c595e6b08d4d86bf3854b982cd8d6acf74c5a.mobi
```


Build a reader version of the project, along with any other versions that you'd like to make available to download

```
$ bber build reader epub mobi
```

Copy the assets that you would like to make downloadable to the project-reader directory

```
$ cp *.epub *.mobi ./project-reader
```

Copy the contents of the project-reader folder to the local Dat folder you specified earlier. 

Navigate to the **Files** tab in Beaker Browser, click the **Review n changes** button, and then click the **Publish all** button.

Click the **Share** button and copy the link. 

Navigate to the [New Archive](https://hashbase.io/new-archive) page on Hashbase.io, add the title for the project, paste in the Dat URI, and click **Add Archive**. 

When the upload is complete the project will be available at your Hashbase URI. 

