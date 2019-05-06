The main components of this application are:

Ruby  version - 2.4.1
Rails version - 5.2.0
Mongo DB version - 4.0.1
AWS S3 for storing geojson files

API Structure

The API is based on REST Architecture
The GRAPE Framework is used to build the API
Documentation is managed via swagger - https://gis-api.aiesec.org/swagger


Required system packages
This is not an exhaustive list, feel free to add more as you find them.


sudo apt-get install libgeos-dev
sudo apt-get install libproj-dev Getting Started'

Run rails ingest_all:geojsons_task

Create an Admin user with the console

This README would normally document whatever steps are necessary to get the application up and running.

Things you may want to cover:

Ruby version

System dependencies

Configuration

Database creation

Database initialization

How to run the test suite

Services (job queues, cache servers, search engines, etc.)

Deployment instructions

Databases City Boundaries has_many	has_one * Department ----------> Levels ----------> Geometry |has_many ----------> Numpoint Distributions Public Assets has_many	has_many	has_many	has_many * ServiceCaategory ----------> Services -----------> ServiceMetrics ----------> ServiceAssets ------------> Geometry

  						  has_many
  * Grievance ------------> Geometry
Data ingestion instructions

To import Geojsons into DB
rails ingest_all:geojsons_task