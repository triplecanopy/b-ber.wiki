# Deployment

**b-ber** projects can be deployed to remote hosts using the `deploy` command. Deploying the project will upload all the compiled output formats (EPUB, Mobi, Web, Reader, PDF, XML), allow the public to view the reader and web builds, as well as download the EPUB, Mobi, and PDFs of the project.

To deploy a project, you'll need a server and access to the server via the console. The `deploy` command currently only supports uploading to [Amazon S3](https://aws.amazon.com/s3/).

The steps below assume that you're using Amazon S3 to host **b-ber** projects, that you have already created a bucket for your **b-ber** project, and that the permissions of that bucket allow for web hosting. 

1. Update the config.yml with the bucket information. See the documentation [here](/triplecanopy/b-ber/wiki/Configuring-the-Build) for more information about each of the properties.

```yaml
# config.yml

remote_url: https://example.com/
base_path: /books/my-book
bucket_url: s3://my-bucket/my-project
remote_url: http://my-bucket.s3-website-us-east-1.amazonaws.com/my-project
reader_url: http://my-bucket.s3-website-us-east-1.amazonaws.com/my-project/project-reader
```

2. Ensure the proper environment variables are available in the shell:
    - `AWS_ACCESS_KEY_ID`; This can be found in the Security Credentials sub-menu of the AWS console.
    - `AWS_SECRET_ACCESS_KEY`; This can be found in the Security Credentials sub-menu of the AWS console.
    - `BBER_BUCKET_REGION`; The region of your bucket.

**Tip**: Add the environment variables to a shell script that you can source outside of your **b-ber** project directory to avoid having to duplicate the information for each project. 

3. Deploy.

```
$ bber deploy
```
