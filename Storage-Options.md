# Storage Options

> Update 9/24. The current POR is to use Storage Blobs with Static Web Sites.


Models available in the GitHub repo (after being approved and merged into `master`) must be available at a known URL that provides product scales guarantees (availability, performance, security, etc..)

The prototype started with Git Hub Pages, but we believe there are more options to consider:

## Git Hub Pages

- **Pros**: 
   * Integrated into GitHub workflow
   * Integrated CDN
   
- **Cons**: 
   * No control over the publishing process
   * May not yet support 99.95% SLA
   * Feature new and still evolving

## Git Hub Raw
- **Pros**: 
   * No need to copy files

- **Cons**: 
   * Unclear SLA
   * File headers need to be corrected

## Storage (Blobs)

- **Pros**: 
    * Solid, well-known azure service
    * CDN integrated
    * Clear path to JEDI deployment
    * Azure SLA
    * Multiple storage deployments to mitigate outage 

- **Cons**: 
    * Additional complexity in solution
    * Incremental support costs 
    * Require to configure credentials to access Storage