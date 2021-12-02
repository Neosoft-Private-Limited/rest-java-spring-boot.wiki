### Caching

**Caching** refers to the process of storing frequently used data so that those data can be served much faster for any future requests. So we take the most frequently used data and copy it into temporary storage so that it can be accessed much faster in future calls from the client. Caching significantly improves the performance of an application, reducing the complexity to generate content.

### Caching Strategies

* Cache Aside
* Write-Through Cache
* Read-Through Cache
* Write-Back

## Cache Aside

In this caching strategy, the cache is logically placed at the side and the application directly communicates with the cache and the database to know if the requested information is present or not. 

The followings are the characteristics of the pattern.

* When an application needs data, first it looks in the cache.
* If the data available in the cache, then application will use the data from the cache, otherwise data is retrieved from the database and the cache entry will be updated.

### Dependency

 we have to add a dependency to the cache starter

     implementation 'org.springframework.boot:spring-boot-starter-cache'

### Cache Aside Annotations

* @EnableCaching
    
  We can enable the caching feature simply by adding the @EnableCaching annotation to any of the configuration classes:
    


       @EnableCaching
       public class CachingConfig {
           @Bean
           public CacheManager cacheManager() {
                return new ConcurrentMapCacheManager("addresses");
           }
       }

* @Cacheable

  we can provide a cache name by using the value or cacheNames attribute.

        @Cacheable(value = "cacheAside",key = "#id")
        public Optional<CacheAsideEntity> findById(Long id) {
             return cacheAsideEntityRepository.findById(id);
        }


* @CachePut

   It is used when we want to update the cache without interfering the method execution. It means the method will always execute, and its result will be 
   placed into the cache. It supports the attributes of @Cacheable annotation.

        @CachePut(value = "cacheAside",key = "#cacheAside.id")
        public CacheAsideEntity save(CacheAsideDTO sampleEntityDTO) {
    	    CacheAsideEntity cacheAsideEntity = cacheAsideEntityMapper.dtoToEntity(sampleEntityDTO);
            return cacheAsideEntityRepository.save(sampleEntity);
        }

* @CacheEvict

   We can use the @CacheEvict annotation to indicate the removal of one or more/all values so that fresh values can be loaded into the cache again:


        @CacheEvict(value = "sampleEntity",allEntries = false,key = "#id")
        public boolean deleteById(Long id) {
              sampleEntityRepository.deleteById(id);
	      return true;
        }

###  Code Walkthrough Video:



## Write-Through Cache

   In this method, the information is first written to the cache before the main database. The cache is logically in between the Application, through which the client interacts, and the database. Therefore, if a client requests for anything the application does not have to check in the cache for its availability since it is already there. It directly retrieves from the cache memory and serves the client.


