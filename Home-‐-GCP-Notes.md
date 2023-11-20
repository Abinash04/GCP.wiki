Welcome to the GCP wiki!

NAME
    gcloud - manage Google Cloud resources and developer workflow

SYNOPSIS
    gcloud GROUP | COMMAND [--account=ACCOUNT]
        [--billing-project=BILLING_PROJECT] [--configuration=CONFIGURATION]
        [--flags-file=YAML_FILE] [--flatten=[KEY,...]] [--format=FORMAT]
        [--help] [--project=PROJECT_ID] [--quiet, -q]
        [--verbosity=VERBOSITY; default="warning"] [--version, -v] [-h]
        [--access-token-file=ACCESS_TOKEN_FILE]
        [--impersonate-service-account=SERVICE_ACCOUNT_EMAILS] [--log-http]
        [--trace-token=TRACE_TOKEN] [--no-user-output-enabled]

:...skipping...
Welcome to Cloud Shell! Type "help" to get started.
Your Cloud Platform project in this session is set to first-project-405718.
Use “gcloud config set project [PROJECT_ID]” to change to a different project.
abinash_behera04@cloudshell:~ (first-project-405718)$ gcloud help
abinash_behera04@cloudshell:~ (first-project-405718)$ gcloud projects list
PROJECT_ID: cryptocurrency-tracker-ab0605
NAME: cryptocurrency-tracker
PROJECT_NUMBER: 919712692847

PROJECT_ID: divine-cortex-313307
NAME: My First Project
PROJECT_NUMBER: 804239304394

PROJECT_ID: first-project-405718
NAME: First-Project
PROJECT_NUMBER: 895453193647

PROJECT_ID: netflix-clone-e9014
NAME: netflix-clone
PROJECT_NUMBER: 81316720948

PROJECT_ID: strategic-pier-405310
NAME: My First Project
PROJECT_NUMBER: 258644688286
abinash_behera04@cloudshell:~ (first-project-405718)$ gcloud config set project First-Project-405718
WARNING: You do not appear to have access to project [First-Project-405718] or it does not exist.
Are you sure you wish to set property [core/project] to First-Project-405718?

Do you want to continue (Y/n)?  y

ERROR: (gcloud.config.set) The project property must be set to a valid project ID, not the project name [First-Project-405718]
To set your project, run:

  $ gcloud config set project PROJECT_ID

or to unset it, run:

  $ gcloud config unset project
abinash_behera04@cloudshell:~ (first-project-405718)$ gcloud config set project first-project-405718
Updated property [core/project].
abinash_behera04@cloudshell:~ (first-project-405718)$ gcloud app create
You are creating an app for project [first-project-405718].
WARNING: Creating an App Engine application for a project is irreversible and the region
cannot be changed. More information about regions is at
<https://cloud.google.com/appengine/docs/locations>.

Please choose the region where you want your App Engine application located:

 [1] asia-east1    (supports standard and flexible)
 [2] asia-east2    (supports standard and flexible and search_api)
 [3] asia-northeast1 (supports standard and flexible and search_api)
 [4] asia-northeast2 (supports standard and flexible and search_api)
 [5] asia-northeast3 (supports standard and flexible and search_api)
 [6] asia-south1   (supports standard and flexible and search_api)
 [7] asia-southeast1 (supports standard and flexible)
 [8] asia-southeast2 (supports standard and flexible and search_api)
 [9] australia-southeast1 (supports standard and flexible and search_api)
 [10] europe-central2 (supports standard and flexible)
 [11] europe-west   (supports standard and flexible and search_api)
 [12] europe-west2  (supports standard and flexible and search_api)
 [13] europe-west3  (supports standard and flexible and search_api)
 [14] europe-west6  (supports standard and flexible and search_api)
 [15] northamerica-northeast1 (supports standard and flexible and search_api)
 [16] southamerica-east1 (supports standard and flexible and search_api)
 [17] us-central    (supports standard and flexible and search_api)
 [18] us-east1      (supports standard and flexible and search_api)
 [19] us-east4      (supports standard and flexible and search_api)
 [20] us-west1      (supports standard and flexible)
 [21] us-west2      (supports standard and flexible and search_api)
 [22] us-west3      (supports standard and flexible and search_api)
 [23] us-west4      (supports standard and flexible and search_api)
 [24] cancel
Please enter your numeric choice:  18

Creating App Engine application in project [first-project-405718] and region [us-east1]....done.                                                                                     
Success! The app is now created. Please use `gcloud app deploy` to deploy your first app.
abinash_behera04@cloudshell:~ (first-project-405718)$ git clone https;//github.com/GoogleCloudPlatform/python-docs-sample
fatal: repository 'https' does not exist
-bash: //github.com/GoogleCloudPlatform/python-docs-sample: No such file or directory
abinash_behera04@cloudshell:~ (first-project-405718)$ git clone https://github.com/GoogleCloudPlatform/python-docs-sample
Cloning into 'python-docs-sample'...
Username for 'https://github.com': Abinash04
Password for 'https://Abinash04@github.com': 
remote: Support for password authentication was removed on August 13, 2021.
remote: Please see https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls for information on currently recommended modes of authentication.
fatal: Authentication failed for 'https://github.com/GoogleCloudPlatform/python-docs-sample/'
abinash_behera04@cloudshell:~ (first-project-405718)$ git clone https://github.com/GoogleCloudPlatform/python-docs-sample
Cloning into 'python-docs-sample'...
Username for 'https://github.com': Abinash04
Password for 'https://Abinash04@github.com': 
remote: Support for password authentication was removed on August 13, 2021.
remote: Please see https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls for information on currently recommended modes of authentication.
fatal: Authentication failed for 'https://github.com/GoogleCloudPlatform/python-docs-sample/'
abinash_behera04@cloudshell:~ (first-project-405718)$ git clone https://github.com/GoogleCloudPlatform/python-docs-sample
Cloning into 'python-docs-sample'...
Username for 'https://github.com': Abinash04
Password for 'https://Abinash04@github.com': 
remote: Repository not found.
fatal: repository 'https://github.com/GoogleCloudPlatform/python-docs-sample/' not found
abinash_behera04@cloudshell:~ (first-project-405718)$ git clone https://github.com/GoogleCloudPlatform/python-docs-samples
Cloning into 'python-docs-samples'...
remote: Enumerating objects: 107852, done.
remote: Counting objects: 100% (465/465), done.
remote: Compressing objects: 100% (334/334), done.
remote: Total 107852 (delta 195), reused 315 (delta 122), pack-reused 107387
Receiving objects: 100% (107852/107852), 215.88 MiB | 15.97 MiB/s, done.
Resolving deltas: 100% (64498/64498), done.
Updating files: 100% (4854/4854), done.
abinash_behera04@cloudshell:~ (first-project-405718)$ ls
python-docs-samples  README-cloudshell.txt
abinash_behera04@cloudshell:~ (first-project-405718)$ cd python-docs-samples/
abinash_behera04@cloudshell:~/python-docs-samples (first-project-405718)$ ls
appengine              cdn                      datacatalog               eventarc           logging              owlbot.py             secretmanager       translate
asset                  cloudbuild               dataflow                  favicon.ico        MAC_SETUP.md         people-and-planet-ai  securitycenter      video
auth                   cloud-media-livestream   datalabeling              firestore          Makefile             practice-folder       SECURITY.md         videointelligence
AUTHORING_GUIDE.md     cloud_scheduler          dataproc                  functions          media                privateca             servicedirectory    vision
automl                 cloud-sql                datastore                 generative_ai      media_cdn            profiler              service_extensions  vmwareengine
batch                  cloud_tasks              dialogflow                healthcare         media-translation    pubsub                spanner             webrisk
bigquery               CODE_OF_CONDUCT.md       dialogflow-cx             iam                memorystore          pubsublite            speech              workflows
bigquery-connection    composer                 discoveryengine           iap                ml_engine            pytest.ini            storage
bigquery-datatransfer  compute                  dlp                       iot                monitoring           README.md             storagetransfer
bigquery-migration     contact-center-insights  dns                       jobs               notebooks            recaptcha_enterprise  tables
bigquery-reservation   container                documentai                kms                noxfile_config.py    renovate.json         talent
bigquery_storage       containeranalysis        endpoints                 kubernetes_engine  noxfile-template.py  retail                testing
billing                contentwarehouse         enterpriseknowledgegraph  language           opencensus           run                   texttospeech
blog                   CONTRIBUTING.md          error_reporting           LICENSE            optimization         scripts               trace
abinash_behera04@cloudshell:~/python-docs-samples (first-project-405718)$ cd appengine/
abinash_behera04@cloudshell:~/python-docs-samples/appengine (first-project-405718)$ ls
flexible  flexible_python37_and_earlier  standard  standard_python3
abinash_behera04@cloudshell:~/python-docs-samples/appengine (first-project-405718)$ cd standard_python3/
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3 (first-project-405718)$ ls
bigquery  building-an-app  bundled-services  cloudsql  custom-server  django  hello_world  migration  pubsub  redis  spanner  warmup
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3 (first-project-405718)$ cd hello_world/
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3/hello_world (first-project-405718)$ ls
app.yaml  main.py  main_test.py  requirements-test.txt  requirements.txt
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3/hello_world (first-project-405718)$ cat app.yaml 
# Copyright 2021 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

runtime: python39
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3/hello_world (first-project-405718)$ cat main.py
# Copyright 2018 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# [START gae_python38_app]
# [START gae_python3_app]
from flask import Flask


# If `entrypoint` is not defined in app.yaml, App Engine will look for an app
# called `app` in `main.py`.
app = Flask(__name__)


@app.route("/")
def hello():
    """Return a friendly HTTP greeting.

    Returns:
        A string with the words 'Hello World!'.
    """
    return "Hello World!"


if __name__ == "__main__":
    # This is used when running locally only. When deploying to Google App
    # Engine, a webserver process such as Gunicorn will serve the app. You
    # can configure startup instructions by adding `entrypoint` to app.yaml.
    app.run(host="127.0.0.1", port=8080, debug=True)
# [END gae_python3_app]
# [END gae_python38_app]
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3/hello_world (first-project-405718)$ ls
app.yaml  main.py  main_test.py  requirements-test.txt  requirements.txt
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3/hello_world (first-project-405718)$ gcloud app deploy app.yaml
Services to deploy:

descriptor:                  [/home/abinash_behera04/python-docs-samples/appengine/standard_python3/hello_world/app.yaml]
source:                      [/home/abinash_behera04/python-docs-samples/appengine/standard_python3/hello_world]
target project:              [first-project-405718]
target service:              [default]
target version:              [20231120t190911]
target url:                  [https://first-project-405718.ue.r.appspot.com]
target service account:      [first-project-405718@appspot.gserviceaccount.com]


Do you want to continue (Y/n)?  y

Beginning deployment of service [default]...
Created .gcloudignore file. See `gcloud topic gcloudignore` for details.
Uploading 6 files to Google Cloud Storage
17%
33%
50%
67%
83%
100%
100%
File upload done.
Updating service [default]...done.                                                                                                                                                   
Setting traffic split for service [default]...done.                                                                                                                                  
Deployed service [default] to [https://first-project-405718.ue.r.appspot.com]

You can stream logs from the command line by running:
  $ gcloud app logs tail -s default

To view your application in the web browser run:
  $ gcloud app browse
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3/hello_world (first-project-405718)$ gcloud app browse
Did not detect your browser. Go to this link to view your app:
https://first-project-405718.ue.r.appspot.com
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3/hello_world (first-project-405718)$ gcloud app describe
authDomain: gmail.com
codeBucket: staging.first-project-405718.appspot.com
databaseType: CLOUD_DATASTORE_COMPATIBILITY
defaultBucket: first-project-405718.appspot.com
defaultHostname: first-project-405718.ue.r.appspot.com
featureSettings:
  splitHealthChecks: true
  useContainerOptimizedOs: true
gcrDomain: us.gcr.io
id: first-project-405718
locationId: us-east1
name: apps/first-project-405718
serviceAccount: first-project-405718@appspot.gserviceaccount.com
servingStatus: SERVING
abinash_behera04@cloudshell:~/python-docs-samples/appengine/standard_python3/hello_world (first-project-405718)$ ````