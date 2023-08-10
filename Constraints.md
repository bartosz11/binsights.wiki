## Constraints and things to know before running

Below I listed some of the things you probably want to know before spinning up an instance, this is a sort of a "more technical" FAQ extension.

### App structure  

The whole app is made with "1 instance per organization" structure. This means that all entities (except invite codes) can be accessed by all registered users. Example: if you create an application, an user you've invited can delete it, etc.

### App requires (might require) its own InfluxDB instance

As the app creates a bucket for each application, an error might occur if the requested bucket name is taken. It's sort of an unexpected error, as InfluxDB 2.0 Java client doesn't really allow to catch it as an exception. Basically: you might see some errors and exceptions if you mess with the InfluxDB instance the app uses. Note that bucket's retention period **can** be changed and shouldn't cause any harm.

### Registering in app doesn't grant access to InfluxDB

Due to "security reasons". If a user registers just to disable a schema for example, why would you instantly give them an InfluxDB account? Metrics you store might contain somewhat sensitive data.

### InfluxDB doesn't allow changing types of columns  

The structure of a record which the app writes to InfluxDB is pretty simple: bucket name matches the one assigned to the app, measurement "name?" matches the value of "id" in metrics post request, all fields in "data" get saved as they should be. There's also a reserved ``x_schema_version`` field which contains the version of schema which was used to process the request. Seems pretty normal, right? Well, if you've read more about InfluxDB (or read this section's header) you probably know that it doesn't allow to change the types of columns (fields) for already existing measurements. This means that if a user posts metrics using schema V1 where field ``ramUsage`` is stored as "long" data type, and then posts metrics again (assuming they didn't change their ID, which assuming is generated one time on client side can be pretty hard to force-change), but using schema V2 where ``ramUsage`` is stored as double (let's say they switched from storing it as 
GB's used to percentage). The client will get an error which will not be really informative (~~shoutout to influxdb-client-java~~). However, there's a simple workaround: prefix your field names in schemas with schema version, so for example ``v1_ramUsage`` and ``v2_ramUsage``. Remember that InfluxDB field names can't contain dots, so if your schema version contains it, replace it with an underscore. Why am I not doing it automatically? ~~well, why would I~~