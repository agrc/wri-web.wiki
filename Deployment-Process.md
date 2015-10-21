# AT deployment procedure. 

_We will begin every Wednesday at 9AM._

1. Database Update
  * Copy pending database changes from Dev to AT database
  * Run DB compare tool to ensure they are identical
  * Notify team of success [DBA]
1. Run Map Service Updates
  * [ ] If needed, run [wri-db ETL scripts](https://github.com/agrc/wri-db)
  * [ ] If needed, publish [wri-webapi](https://github.com/agrc/wri-webapi) in release configuration.
  * If needed, publish map services.
      * [ ] `Features`
      * [ ] `Projects`
      * [ ] `Reference`
  * [ ] If needed, publish [ZipToGraphics](https://github.com/agrc/wri-web/tree/master/scripts/ZipToGraphics)
  * [ ] Notify team of success [AGRC]
1. Deploy Subversion Changes
  * Notify team of success [DTS]