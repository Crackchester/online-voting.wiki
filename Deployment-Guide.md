Whilst there are many ways to deploy a website that requires a database (and if you are technically competent, feel free to explore these ways) we present here what we consider the simplest way to deploy and manage the whole platform.

Beware, here be dragons. Since we rely on cloud computing to deploy the site, and since cloud computing is a rapidly evolving space, not everything presented here may be true at the time you are reading. If you find anything that is incorrect, please let us know by [raising an issue](https://github.com/Crackchester/online-voting/issues) (assuming that there are no existing issues for the same problem you are experiencing).

The platform runs using Node.js and leverages a MongoDB backend. MongoDB has a free cloud hosting service called [Atlas](https://www.mongodb.com/cloud/atlas) which we will use for the database. To run the server and to send emails we will be using Amazon Web Services (AWS). Don't worry though, everything will be free tier, so you won't need to spend a penny. We do not provide instructions for your domain name provider, since there are so many options out there. You will, however, be required to add some DNS records to your domain name provider, so ensure you know how to do this. If you are REALLY getting stuck, please contact us directly.

## Contents

* [[MongoDB Deployment]]
* [[Amazon SES Deployment]]
* [[Amazon EC2 Deployment]]
* [[SSL Certificate Configuration]]
* [[Installation Guide]]