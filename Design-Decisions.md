The Akka.Persistence.Linq2Db plugin utilizes Linq2Db as the Micro-ORM.

 - [It's Fast on reads](https://github.com/FransBouma/RawDataAccessBencher/blob/b11ba177e00ce21d95aaba28dba19b29ae4a6e79/Results/20201112_net5_ef5.txt#L52) and [Not memory hungry](https://github.com/FransBouma/RawDataAccessBencher/blob/b11ba177e00ce21d95aaba28dba19b29ae4a6e79/Results/20201112_net5_ef5.txt#L74)

 - Linq2Db has put a large emphasis on both performance as well as Cross DB Compatibility. Database-specific quirks like parameter sizing and column typing are handled transparently or in our specific configurations.

 - Any suggestions/improvements for specific databases can be suggested to Linq2Db community, which has a track record of good turn-around. This benefits the larger .NET community.