# Problem Statement

There are millions of restaurants all around the world having different dishes with numerous reviews spread around the internet. We would like to design and implement a website that includes recommondations and reviews for different restaurants from different customers and help restaurants and customers find what they want in a easy way among this millions of data.

# Proposed Solution

A web application will be proposed and implemented including some functions: restaurant owners can display their information and dishes to customers, meanwhile reviews from customers can be viewed, while customers can read reviews from previous customers and write their own reviews. Besides, customers can follow other customers and add some restaurants to their favorite lists.

# Potential Domain Objects (3)

## Relations with Other Domain Objects (2)

1. Restaurants

A restaurant is an object that contains the restaurant id, name, rating, reviews etc.

2. Reviews

A review is an object that contains the name of reviewers and the review itself.

3. Dishes

A dish is an object that contains the name of the dish.

# Potential Human Users (3)

1. Admins

Administrators are users who have access to create, read, update and delete any data in our system. 

2. Restaurant owners

Restaurant owners are users who own restaurants and have access to update information of restaurants and read reviews from customers.

3. Customers

Customers are users who eat food in restaurants and have access to read information and reviews of restaurants and write reviews for different dishes.

## Goals User Could Accomplish (3)

## Relations with Other Users (2)

## Relations with Domain Objects (2)

# API Research

The Yelp Fusion APIs are RESTful APIs and users can retrieve business review and rating, information for a particular geographic region or location.display review information for a particular business, determine accurate neighborhood name information for a particular location, track recent reviews for a particular business, display pictures of highly rated local businesses and of the top reviewers for that business, determine a particular business' review and rating information based on the phone number for that business. The default output is JSON. This output format was chosen due to the availability of JSON parsers in many languages. The following Yelp Fusion APIs are available: Search, Phone Number Search, Business Search, Transaction, Reviews, and Autcomplete - each API has a separate ProgrammableWeb entry.