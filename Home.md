Welcome to the openshift-config wiki!

# Openshift User Authentication

<pre>    here are several OpenShift resources related to authentication and authorization. The following is a list of the primary resource types 
and their definitions:</pre>

## User

<pre>    In the OpenShift Container Platform architecture, users are entities that interact with the API server. The user resource represents an 
actor within the system. Assign permissions by adding roles to the user directly or to the groups of which the user is a member.</pre>

## Identity

<pre>    The identity resource keeps a record of successful authentication attempts from a specific user and identity provider. Any data concerning the 
source of the authentication is stored on the identity. Only a single user resource is associated with an identity resource.</pre>

## Service Account

<pre>    In OpenShift, applications can communicate with the API independently when user credentials cannot be acquired. To preserve the integrity of 
a regular user's credentials, credentials are not shared and service accounts are used instead. Service accounts enable you to control API access 
without the need to borrow a regular user's credentials.</pre>

## Group

<pre>    Groups represent a specific set of users. Users are assigned to one or to multiple groups. Groups are leveraged when implementing authorization
 policies to assign permissions to multiple users at the same time. For example, if you want to allow twenty users access to objects within a project, 
then it is advantageous to use a group instead of granting access to each of the users individually. OpenShift Container Platform also provides system 
groups or virtual groups that are provisioned automatically by the cluster.</pre>

## Role

<pre>    A role defines a set of permissions that enables a user to perform API operations over one or more resource types. You grant permissions to
 users, groups, and service accounts by assigning roles to them.

    User and identity resources are usually not created in advance. They are usually created automatically by OpenShift after a successful interactive
 log in using OAuth.</pre>
 