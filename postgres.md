Update query using the repo:
    
```
@Modifying
@Transactional
@Query(value = "UPDATE db.animal  SET status = :status WHERE id= :id AND name= :name", nativeQuery = true)
public int updateRollOverStatus(@Param("id") String id,
                                 @Param("name") String name, @Param("status")Boolean status);
```




