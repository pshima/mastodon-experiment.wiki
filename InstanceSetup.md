`sudo yum install docker git`

`sudo service docker start`


`sudo usermod -a -G docker ec2-user`

% logout and back in

`sudo curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose`
`sudo chmod +x /usr/local/bin/docker-compose`
`docker-compose version`

`git clone https://github.com/pshima/mastodon-experiment.git`

From local

`% scp .env.production.mastadaon.casa ec2-user@34.219.176.106:`

`mv .env.production.mastadaon.casa mastodon-experiment/mastodon/.env.production`

`cd mastodon-experiment/mastodon/`


`docker-compose up -d`

