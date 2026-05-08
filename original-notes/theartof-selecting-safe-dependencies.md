# Curating Secure Software Dependencies
### The Art of Selecting Safe Dependencies

Frithjof Hoffmann -> DACH  | ReversingLabs.com

Museum NaturKunde (Natural History Museum) -> Berlin



Presenter compare software as museum.


How do you decide what goes in the museum

Cisco had a component that was opensource. Cisco add to be opensourced

90% of you code comes from external sources. Open Source Software (OSS). 

We have more repositories than LOC (Lines of Code).

The example of the guys in Nebraska that created 

Log4shell is the most famous example of supply chain attack.


Josh Junon -> https://github.com/joshua-junon chalk.js


## What is the diff between a Direct and a Transitive Dependency?

**Direct Dependency:** A package that you explicitly list in your project's dependency manifest (e.g., `package.json`, `requirements.txt`).

**Transitive Dependency:** A package that is pulled in because it is a dependency of one of your direct dependencies.

Example:
```

Project -> Express (Direct)
Express -> Body-parser (Transitive)

```


Impact May be either:
* Cultural:(Permanent gap, Damanaged integrity)
* Security ()
* Legal & Investigatives


Reality dependency updates are frequently delayed.


What does 15 mns mean to you?
Some threat actors list recent CVE then in less thant 15mns they exploited the vulnerability.

The maintainer can take at least 2 days to patch and release a new version.


Evaluating opensource security
What we can do during the gap (time between the announcement of a vulnerability and the release of a patch):


Check your SBOM (Software Bill of Materials). This is a list of all the dependencies in your project.


C

KVE: Known Exploited Vulnerabilities. A list of all the CVEs that have been exploited in the wild.


SBOM(Software Bill of Materials)
CycloneDX -> https://cyclonedx.org/
SPDX -> https://spdx.dev/

Specific list of parts needed to build a complete and shippable product.

Supply Chain:

* Suppliers
* Warehoures
* Manufacturers
* Finished Goods


How to update and maintain?


Be As prepared As possible

Dependancy 




### Interesting Links and projects

* https://github.com/joshua-junon/npm-package-checklist
* Gardner Museum Hack -> https://www.gardnermuseum.org/about/history/the-heist
* Every rules is based on in incidents in the past. From FAA can be applied to software. 
* SecureSoftware
* https://github.com/DependencyTrack/dependency-track
* cifs