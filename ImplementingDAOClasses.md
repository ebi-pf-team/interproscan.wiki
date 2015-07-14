

# Introduction

InterProScan 5 makes use of the Java Persistence API (JPA) for database access.  To improve code reuse and factor out basic CRUD operations, a generic JPA DAO interface / implementation is provided that can be used "out of the box" or can be extended for more complex transactions.


# Classes in the `genericjpadao` Module

To provide basic CRUD functionality for any JPA / hibernate Entity bean, a GenericDAO interface and implementation are provided in the **genericjpadao** module:

  * Interface: [uk.ac.ebi.interpro.scan.genericjpadao.GenericDAO](http://code.google.com/p/interproscan/source/browse/trunk/core/generic-jpa-dao/src/main/java/uk/ac/ebi/interpro/scan/genericjpadao/GenericDAO.java)
  * Implementation: [uk.ac.ebi.interpro.scan.genericjpadao.GenericDAOImpl](http://code.google.com/p/interproscan/source/browse/trunk/core/generic-jpa-dao/src/main/java/uk/ac/ebi/interpro/scan/genericjpadao/GenericDAOImpl.java)

This interface and implementation provide methods including:

```
    T insert(T newInstance);

    Collection<T> insert(Collection<T> newInstances);

    void update(T modifiedInstance);

    T read(PK id);

    T readDeep(PK id, String... deepFields);

    void delete(T persistentObject);

    Long count();

    List<T> retrieveAll();

    int deleteAll();

    Long getMaximumPrimaryKey();
```

Where `T` is an Entity bean.  Note that the `T readDeep(PK id, String... deepFields)` method allows related entities that are annotated with `fetch = FetchType.LAZY` to be retrieved together with the parent entities - the bean field names for the lazy fields should be provided as the String vararg.

If you only required CRUD functionality for an entity, it is **not** necessary to extend the GenericDAOImpl class.  You can configure an Entity specific instance of GenericDAOImpl as a Spring Bean:

```
<bean id="myEntityDAO" class="uk.ac.ebi.interpro.scan.genericjpadao.GenericDAOImpl">
    <constructor-arg value="fully.qualified.entity.Classname"/>
</bean>
```

or alternatively you can instantiate one directly:

```
GenericDaoImpl<EntityClassName, Long> entityDAO = new GenericDaoImpl<EntityClassName, Long>(EntityClassName.class);
```

Note that the second generic type is the type of the primary key. (Always Long objects in I5)

# Extending GenericDAO and GenericDAOImpl

If you need to develop more complex transactions that are not supported by the GenericDAO interface, you should follow this procedure:

  1. In the **persistence** module, extend the GenericDAO interface with your own interface that defines the additional DAO method(s) that you require.
  1. In the **persistence** module, implement your new interface - your implementation should extend GenericDAOImpl.

As an example please take a look at the [uk.ac.ebi.interpro.scan.persistence.CoilsFilteredMatchDAO](http://code.google.com/p/interproscan/source/browse/trunk/core/persistence/src/main/java/uk/ac/ebi/interpro/scan/persistence/CoilsFilteredMatchDAO.java) class.  This defines a single method:

```
public interface CoilsFilteredMatchDAO extends GenericDAO<CoilsMatch, Long> {

    /**
     * Persists a set of ParseCoilsMatch objects as filtered matches:
     * there is no filtering step with Coils.
     *
     * @param coilsMatches being a Set of ParseCoilsMatch objects to be persisted.
     */
    void persist(Set<ParseCoilsMatch> coilsMatches);
}
```

This is then implemented as the [uk.ac.ebi.interpro.scan.persistence.CoilsFilteredMatchDAOImpl](http://code.google.com/p/interproscan/source/browse/trunk/core/persistence/src/main/java/uk/ac/ebi/interpro/scan/persistence/CoilsFilteredMatchDAOImpl.java) class, which implements `CoilsFilteredMatchDAO` and extends `GenericDAOImpl` as follows:

```
public class CoilsFilteredMatchDAOImpl extends GenericDAOImpl<CoilsMatch, Long> implements CoilsFilteredMatchDAO {

    public CoilsFilteredMatchDAOImpl(String version) {
        super(CoilsMatch.class);
        // Rest of implementation omitted for clarity
    }

    @Transactional
    public void persist(Set<ParseCoilsMatch> coilsMatches) {
        // Details omitted for clarity
    }
```

**Important points** to note about this implementation:

  1. The constructor **must** call super with the Class of the Entity bean that the DAO manages.
  1. The DAO method is annotated with `@Transactional`.  This Spring annotation can be nested, i.e. an `@Transactional` method may call other `@Transactional` methods _in other Spring beans_ - the actual database transaction will be around the widest scope of this nesting.

# Modifying GenericDAO / GenericDAOImpl Directly

It may be decided that it is appropriate to add methods to the `GenericDAO` interface itself.  This should **only** be considered for methods that are completely generic to any database transaction - anything specific to InterProScan must be in a separate class in the **persistence** module.
