# AT deployment procedure. 

_We will begin every Wednesday at 9AM._

1. Database Update
  * Copy pending database changes from Dev to AT database
  * Run DB compare tool to ensure they are identical
  * Notify team of success [DBA]
1. Run Map Service Updates
  * If needed build and deploy [wri-web](https://github.com/agrc/wri-web) 
      * [ ] update web app version via `grunt bump` 
      * [ ] build and copy files to dts project via `grunt build-stage and grunt deploy`. 
      * [ ] commit web app changes to dts subversion via `git add --all` and `git svn dcommit`
  * [ ] If needed, run [wri-db ETL scripts](https://github.com/agrc/wri-db)
  * [ ] If needed, publish [wri-webapi](https://github.com/agrc/wri-webapi) in release configuration.
  * If needed, publish map services.
      * [ ] Features
      * [ ] Projects
      * [ ] Reference
      * [ ] UtahPLSS
        * Levels 10 - 19
        * Cache 10-17 then set to dynamic cache
  * If needed, publish gp services.
     * [ ] [ZipToGraphics](https://github.com/agrc/wri-web/tree/master/scripts/)
     * [ ] [Summary Report](https://github.com/agrc/wri-web/tree/master/scripts)
     * [ ] [Download](https://github.com/agrc/wri-web/tree/master/scripts/download)
     * [ ] [Print](https://github.com/agrc/wri-web/tree/master/maps/PrintTemplates)
  * [ ] Notify team of success [AGRC]
1. Deploy Subversion Changes
  * Notify team of success [DTS]