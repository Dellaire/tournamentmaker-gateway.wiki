There seems to be an issue while using the _Spring Tool Suite_ to retrieve transitive denepdencies to `RxJava`. The following dependency has to be added explicitely to get the application running:

```<dependency>
			<groupId>io.reactivex</groupId>
			<artifactId>rxjava</artifactId>
			<version>1.3.0</version>
</dependency>```