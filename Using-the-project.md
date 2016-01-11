All artefacts of this project are available on Maven’s central repository, which makes it easy to use in your project.

If you are using Maven, simply declare the following dependencies:
* cache-invalidation-core:  
`    <dependency>`  
`        <groupId>com.github.ppodgorsek.cache</groupId>`  
`        <artifactId>cache-invalidation-core</artifactId>`  
`        <version>${cache-invalidation.version}</version>`  
`    </dependency>`

* cache-invalidation-spring:  
`    <dependency>`  
`        <groupId>com.github.ppodgorsek.cache</groupId>`  
`        <artifactId>cache-invalidation-spring</artifactId>`  
`        <version>${cache-invalidation.version}</version>`  
`    </dependency>`

* cache-invalidation-varnish:  
`    <dependency>`  
`        <groupId>com.github.ppodgorsek.cache</groupId>`  
`        <artifactId>cache-invalidation-varnish</artifactId>`  
`        <version>${cache-invalidation.version}</version>`  
`    </dependency>`

`cache-invalidation-core` is the only mandatory one, the others are optional and depend on what layers of cache your project has.