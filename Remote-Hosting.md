# Remote Hosting

Below are examples of how b-ber projects can be hosted remotely. This not meant to be an exhaustive list, but rather to demonstrate a few different approaches that can be taken to publish b-ber projects online. 

## Uploading b-ber projects to a server using FTP

1. Install an FTP manager. ([FileZilla](https://filezilla-project.org/) or [Cyberduck](https://cyberduck.io/).) 

2. Update the **config.yml** file to point at the your domain, which will be passed in later. Note that the filenames for the EPUB and Mobi builds will be the value of the `identifier` field in **metadata.yml**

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

3. Build a Reader version of the project and any other output formats that you'd like to make available to download.

```
$ bber build reader epub mobi
```

4. Open your FTP manager and login to your remote host. 

5. Navigate to your public folder, which is typically named **public_html**. 

6. Upload the contents of the **project-reader** directory to the public folder. 

7. Upload the builds that you would like to make available for download into the same folder. 

## Hosting b-ber projects on Surge.sh

[Surge.sh](https://surge.sh/) offers free hosting and the ability to upload files on the command line. 

1. Install the Surge CLI tool 

```
$ npm i --global surge
```

2. Update the **config.yml** file to point at the Surge domain which will be passed in later. Note that the filenames for the EPUB and Mobi builds will be the value of the `identifier` field in **metadata.yml**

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

3. Build a Reader version of the project and any other output formats that you'd like to make available to download.

```
$ bber build reader epub mobi
```

4. Copy the assets that you would like to make downloadable to the **project-reader** directory.

```
$ cp *.epub *.mobi ./project-reader
```

5. Deploy the project using the Surge CLI tool, passing in the desired domain.

```
$ surge --domain b-ber-all-directives-demo.surge.sh ./project-reader
```

A demo of a b-ber project deployed to Surge, can found [here](http://b-ber-all-directives-demo.surge.sh/).

## Hosting b-ber projects as Dat archives on Hashbase.

[Dat](https://www.datprotocol.com/) is a new p2p hypermedia protocol and [Hashbase](https://hashbase.io/about) is a public peer for files published with the Dat protocol. This example requires using [Beaker](https://beakerbrowser.com/), an experimental browser that supports the Dat protocol.

1. Install [Beaker](https://beakerbrowser.com/).

2. Open Beaker Browser and select **Website** from the **Create New** option in the menu. 

3. Navigate to the **Settings** tab and click **Set local folder**. 

4. Choose the local folder and click **Set directory**.

5. Update the **config.yml** file to point to the URI of your Dat project. Note that the filenames for the EPUB and Mobi builds will be the value of the `identifier` field in **metadata.yml**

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

6. Build a Reader version of the project and any other output formats that you'd like to make available to download.

```
$ bber build reader epub mobi
```

7. Copy the assets that you would like to make downloadable to the **project-reader** directory

```
$ cp *.epub *.mobi ./project-reader
```

8. Copy the contents of the **project-reader** folder to the local Dat folder that was specified. 

9. Navigate to the **Files** tab in Beaker, click the **Review n changes** button, then click the **Publish all** button.

10. Click the **Share** button and copy the link. 

11. Navigate to the [New Archive](https://hashbase.io/new-archive) page on [Hashbase](https://hashbase.io/), add the title for the project, paste in the Dat URI, and click **Add Archive**. 

12. When the upload is complete the project will be available at your Hashbase URI. 

A demo of a b-ber project deployed using Dat can be found here: `dat://b-ber-all-directives-demo.hashbase.io` (requires [Beaker Browser](https://beakerbrowser.com/)).

