***

* 生成web项目
```
  * mvn archetype:generate -DgroupId=com.yiben -DartifactId=yibenshow -DarchetypeArtifactId=maven-archetype-webapp -DinteractivMode=false
```

* 安装jar包
```
  *  mvn install:install-file -Dfile=hive-exec-0.13.1.jar -DgroupId=org.apache.hive -DartifactId=hive-exec -Dversion=0.13.0 -Dpackaging=jar
```

* 打包依赖包

```
<build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
                <version>2.5.5</version>
                <configuration>
                    <archive>
                        <manifest>
                            <mainClass>cst.stream.open.CSTHiveToKafka</mainClass>
                        </manifest>
                    </archive>
                    <descriptorRefs>
                        <descriptorRef>jar-with-dependencies</descriptorRef>
                    </descriptorRefs>
                </configuration>
                <executions>
                    <execution>
                        <id>make-assembly</id>
                        <phase>package</phase>
                        <goals>
                            <goal>single</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>

        </plugins>
    </build>
```

***