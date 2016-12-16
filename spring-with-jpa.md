```xml
<jpa:repositories base-package="com.nomura.sdt.domain.entity, com.nomura.sdt.domain.repository, com.nomura.sdt.domain.repository.search,  com.nomura.sdt.domain.repository.nav, com.nomura.sdt.domain.repository.health" repository-impl-postfix="Impl"
    entity-manager-factory-ref="entityManagerFactory" 
    transaction-manager-ref="transactionManager" />

  <bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager"
    p:entityManagerFactory-ref="entityManagerFactory" /> 
    
  <bean id="entityManagerFactory" class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean"
    p:persistenceXmlLocation="classpath:META-INF/sdt-persistence.xml"
    p:persistenceUnitName="hibernatePersistenceUnit"
    p:packagesToScan="com.nomura.sdt.domain.entity"
    p:dataSource-ref="dataSource">
    <property name="jpaProperties">
      <props>
        <prop key="hibernate.hbm2ddl.auto">${hibernate.hbm2ddl.auto}</prop>
        <prop key="hibernate.dialect">${hibernate.dialect}</prop>
        <prop key="hibernate.show_sql">true</prop>
        <prop key="hibernate.format_sql">false</prop>
        <prop key="hibernate.default_batch_fetch_size">100</prop>
        <prop key="hibernate.generate_statistics">false</prop>
        <prop key="hibernate.search.lucene_version">${hibernate.search.lucene_version}</prop>
        <prop key="hibernate.search.default.directory_provider">${hibernate.search.default.directory_provider}</prop>
        <prop key="hibernate.search.default.indexBase">${hibernate.search.default.indexBase}</prop>
      </props>
    </property>
  </bean>
```