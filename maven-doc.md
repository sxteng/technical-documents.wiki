# maven文档

http://maven.apache.org/plugins/maven-resources-plugin/examples/filter.html



pom.xml

#### resources 插件     

对打jar包的

[resource maven 文档地址]( http://maven.apache.org/plugins/maven-resources-plugin/examples/include-exclude.html)	

```xml
  <build>
      <!-- 只对 properties 和 logback.xml 文件进行占位符替换  -->
		<resources>
            
			<resource>
				<directory>src/main/resources</directory>
				<filtering>false</filtering>
				<excludes>
					<exclude>**/*.properties</exclude>
                    <exclude>logback.xml</exclude>
				</excludes>
			</resource>
            
			<resource>
				<directory>src/main/resources</directory>
				<filtering>true</filtering>
				<includes>
					<include>**/*.properties</include>
                    <include>logback.xml</include>
				</includes>
			</resource>
            
		</resources>
  </build>
```



- filtering  true  占位符替换 ,false  不占位符替换
- excludes  exclude 排除指定的文件,不打包 classpath下
- includes  include 包含指定的文件, 打包在classpath下所发生的



#### maven-war-plugin 插件

[maven-war-plugin 文档地址](http://maven.apache.org/plugins/maven-war-plugin/examples/adding-filtering-webresources.html)

```xml
<build>
 
    <plugins>
      <plugin>
        <artifactId>maven-war-plugin</artifactId>
        <version>2.4</version>
        <configuration>
          <webResources>
            <resource>
              <directory>src/main/resources</directory>
              <targetPath>WEB-INF/classes</targetPath>
              <filtering>false</filtering>
              <excludes>
                <exclude>**/*.properties</exclude>
                <exclude>logback.xml</exclude>
              </excludes>
            </resource>
           <!--  properties 和 logback.xml 文件进行占位符替换,其余不替换  -->
            <resource>
              <directory>src/main/resources</directory>
              <targetPath>WEB-INF/classes</targetPath>
              <filtering>true</filtering>
              <includes>
                <include>**/*.properties</include>
                <include>logback.xml</include>
              </includes>
            </resource>
             <!-- 对 WEB-INF/conf下的文件进行占位符过滤-->
            <resource>
              <directory>src/main/webapp</directory>
              <filtering>true</filtering>
              <includes>
                <include>WEB-INF/conf/**</include>
              </includes>
            </resource>

          </webResources>

          <failOnMissingWebXml>false</failOnMissingWebXml>
          <!--将类文件打成jar包 -->
          <archiveClasses>true</archiveClasses>
          <attachClasses>true</attachClasses>
        </configuration>
      </plugin>
    </plugins>

</build>
```



- <packagingIncludes>







```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-war-plugin</artifactId>
    <configuration>
        <webResources>
            <resource>
                <directory>src/main/resources</directory>
                <targetPath>WEB-INF/classes</targetPath>
                <filtering>true</filtering>
            </resource>
        </webResources>
        <dependentWarExcludes>WEB-INF/lib/**</dependentWarExcludes>
        <packagingExcludes>WEB-INF/lib/*.jar</packagingExcludes>
    </configuration>
</plugin>
```

