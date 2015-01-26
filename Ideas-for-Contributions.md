This is of ideas for contribution to Orleans.
We categorize them in 3 categories: 
* Small - hours of work
* Medium - couple of days of work
* Large - big projects, multiple days up to weeks of work


1. **Project template/wizard for Azure deployment** [Medium]

  * Worker role for silos (in our experience it is better to star a silo as a standalone process and wait on the process handle in the worker roles code)
  * Worker/web role for frontend clients
  * Configuration of diagnostics, ETW tracing, etc.
  * Try Azure SDK plug-in as suggested [here](http://richorama.github.io/2015/01/13/thoughts-on-deploying-orleans/) by @richorama.

2. **Migrate system storage from Azure SDK 1.7 version to 2.5.** [Medium]
  * We had a change for the APIs prepared but  the bigger challenge was the change in errors being returned and their semantics

3.	**Add support for Bond/Avro/other serialization** [Medium/Large]
  * So that it could be used as an option in addition to the built-in Orleans-generated serializers
  * Probably add a message header to indicate serializer used
  * Will be less automatic than the built-in option but compatible with non-.NET clients

4.	**Refactor code generation to use Roslyn instead of CodeDOM** [Medium/Large]

5.	**Cluster monitoring dashboard** [Medium]
  * https://github.com/OrleansContrib/OrleansMonitor may be a good start

6.	**Migrate and update samples from Codeplex** [Small/Medium]

7.	**Migrate documentation from Wiki to HTML-based solution (GitHub pages)** [Small/Medium]

8. **Make system storage fully pluggable, so that we support more than Azure Table and SQL** [Medium/Large]

9 . **Proper support for F#** [Medium/Large]
