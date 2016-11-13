# Welcome to the TravelTime wiki!

## API Documentation
[Users](https://github.com/millingab/traveltime-s/wiki/Users)  
[Events](https://github.com/millingab/traveltime-s/wiki/Events)  
[Locations](https://github.com/millingab/traveltime-s/wiki/Locations)

## Setup Guide

1. Clone the repository using either `git clone https://github.com/millingab/traveltime-s.git` or `git clone git@github.com:millingab/traveltime-s.git` if you are using SSH

2. Inside your project's root directory use `bundle install` to install all gems and dependencies for this project.

3. Start mySQL server using `mysql.server start`. You can stop it later using `mysql.server stop`

4. Set up database and load the schema. `rake db:create` and `rake db:schema:load`

5. Run the server using `rails server -b lvh.me`. Visit `api.lvh.me:3000` for testing
