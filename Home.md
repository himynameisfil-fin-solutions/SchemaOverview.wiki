##  Welcome to the SchemaManager wiki!

1. Options 
    1. HistoricalOptions
        1. master_table.ddl
            1. **Populated by:** HistoricalOptionsIngestor (Move over to Repo Wiki)
                1. CSV Injestor to Mysql
                1. Spring Scheduler
                1. Jenkins and Docker integration
                    1. Uses Jenkins Shared Library to perform the following: 
                        1. Jenkins unit tests and compile jars
                        1. Docker image created and published to DockerHub
                        1. Docker container runs image on host machine
                1. Uses Jars uploaded to network connected Nexus container
                    1. Implements Slack integration to send messages on success
                    1. Implements Custom common File processing utility to process files
            1. **Table Name:** options.historical_options
            1. Contains the Raw Data you would get from historicaloptions [dot] com when turning a csv to mysql table
        1. option_name_lookup_view.ddl
            1. **View Name:** options.option_name_lookup
            1. A lookup view derived from the master table(1i) to get the list of all option names

