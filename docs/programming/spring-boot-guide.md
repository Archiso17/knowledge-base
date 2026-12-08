# Comprehensive Spring Boot Application Guide

## Table of Contents
1. [Project Overview](#project-overview)
2. [Project Setup](#project-setup)
3. [Application Structure](#application-structure)
4. [Core Components](#core-components)
5. [Configuration](#configuration)
6. [Database Setup](#database-setup)
7. [Security Implementation](#security-implementation)
8. [Session Management](#session-management)
9. [Redis Implementation](#redis-implementation)
10. [Kafka Integration](#kafka-integration)
11. [WebSocket Implementation](#websocket-implementation)
12. [Actuator Setup](#actuator-setup)
13. [Building and Running the Application](#building-and-running-the-application)
14. [Testing](#testing)
15. [Appendix: Common Issues and Solutions](#appendix-common-issues-and-solutions)

## Project Overview

Based on the selected dependencies and configurations, we're building a Spring Boot application with the following characteristics:

- **Project Type**: Gradle using Groovy
- **Language**: Java (Java 24)
- **Spring Boot Version**: 3.5.0 (SNAPSHOT)
- **Packaging**: JAR
- **Group ID**: com.example
- **Artifact ID**: springer
- **Package Name**: com.example.springer
- **Description**: Demo project for Spring Boot application

### Selected Dependencies
1. Spring Web
2. Spring Session
3. Spring Security
4. MS SQL Server Driver
5. Spring Data Redis
6. Spring for Apache Kafka
7. WebSocket
8. Spring Boot Actuator

## Project Setup

### Prerequisites
- JDK 24
- Gradle 8.x
- IDE (IntelliJ IDEA, Eclipse, or VS Code recommended)
- MS SQL Server instance
- Redis server
- Apache Kafka broker

### Setting up the project structure

springer/
├── build.gradle
├── settings.gradle
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── springer/
│   │   │               ├── SpringerApplication.java
│   │   │               ├── config/
│   │   │               │   ├── KafkaConfig.java
│   │   │               │   ├── RedisConfig.java
│   │   │               │   ├── SecurityConfig.java
│   │   │               │   ├── SessionConfig.java
│   │   │               │   └── WebSocketConfig.java
│   │   │               ├── controller/
│   │   │               │   ├── ApiController.java
│   │   │               │   ├── HomeController.java
│   │   │               │   └── WebSocketController.java
│   │   │               ├── dto/
│   │   │               │   ├── MessageDTO.java
│   │   │               │   └── UserDTO.java
│   │   │               ├── model/
│   │   │               │   ├── Data.java
│   │   │               │   └── User.java
│   │   │               ├── repository/
│   │   │               │   ├── DataRepository.java
│   │   │               │   └── UserRepository.java
│   │   │               └── service/
│   │   │                   ├── DataService.java
│   │   │                   ├── KafkaService.java
│   │   │                   └── UserService.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── static/
│   │       │   ├── css/
│   │       │   │   └── main.css
│   │       │   └── js/
│   │       │       └── app.js
│   │       └── templates/
│   │           ├── index.html
│   │           └── login.html
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── springer/
│                       ├── SpringerApplicationTests.java
│                       ├── controller/
│                       │   └── ApiControllerTests.java
│                       └── service/
│                           └── UserServiceTests.java
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew
└── gradlew.bat

Create a new Spring Boot project with Gradle. You can use Spring Initializr or create it manually.

#### build.gradle
```groovy
plugins {
    id 'java'
    id 'groovy'
    id 'org.springframework.boot' version '3.5.0-SNAPSHOT'
    id 'io.spring.dependency-management' version '1.1.4'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    sourceCompatibility = '24'
}

repositories {
    mavenCentral()
    maven { url 'https://repo.spring.io/milestone' }
    maven { url 'https://repo.spring.io/snapshot' }
}

dependencies {
    // Core Web
    implementation 'org.springframework.boot:spring-boot-starter-web'
    
    // Security
    implementation 'org.springframework.boot:spring-boot-starter-security'
    
    // Session
    implementation 'org.springframework.session:spring-session-core'
    implementation 'org.springframework.session:spring-session-data-redis'
    
    // Database
    implementation 'com.microsoft.sqlserver:mssql-jdbc'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    
    // Redis
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    
    // Kafka
    implementation 'org.springframework.kafka:spring-kafka'
    
    // WebSocket
    implementation 'org.springframework.boot:spring-boot-starter-websocket'
    
    // Actuator
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    
    // Test dependencies
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.springframework.security:spring-security-test'
    testImplementation 'org.springframework.kafka:spring-kafka-test'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

#### settings.gradle
```groovy
rootProject.name = 'springer'
```

## Application Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── example/
│   │           └── springer/
│   │               ├── SpringerApplication.java
│   │               ├── config/
│   │               │   ├── SecurityConfig.java
│   │               │   ├── WebSocketConfig.java
│   │               │   ├── KafkaConfig.java
│   │               │   ├── RedisConfig.java
│   │               │   └── SessionConfig.java
│   │               ├── controller/
│   │               │   ├── HomeController.java
│   │               │   ├── WebSocketController.java
│   │               │   └── ApiController.java
│   │               ├── service/
│   │               │   ├── UserService.java
│   │               │   ├── KafkaService.java
│   │               │   └── DataService.java
│   │               ├── repository/
│   │               │   ├── UserRepository.java
│   │               │   └── DataRepository.java
│   │               ├── model/
│   │               │   ├── User.java
│   │               │   └── Data.java
│   │               └── dto/
│   │                   ├── UserDTO.java
│   │                   └── MessageDTO.java
│   └── resources/
│       ├── application.properties
│       ├── static/
│       │   ├── css/
│       │   │   └── main.css
│       │   └── js/
│       │       └── app.js
│       └── templates/
│           ├── index.html
│           └── login.html
└── test/
    └── java/
        └── com/
            └── example/
                └── springer/
                    ├── SpringerApplicationTests.java
                    ├── controller/
                    │   └── ApiControllerTests.java
                    └── service/
                        └── UserServiceTests.java
```

## Core Components

### Main Application Class

First, let's create the main application class:

```java
package com.example.springer;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SpringerApplication {

    public static void main(String[] args) {
        SpringApplication.run(SpringerApplication.class, args);
    }
}
```

### Models

#### User.java
```java
package com.example.springer.model;

import jakarta.persistence.*;
import java.io.Serializable;
import java.util.Set;

@Entity
@Table(name = "users")
public class User implements Serializable {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, unique = true)
    private String username;
    
    @Column(nullable = false)
    private String password;
    
    @Column(nullable = false, unique = true)
    private String email;
    
    @ElementCollection(fetch = FetchType.EAGER)
    @CollectionTable(name = "user_roles", joinColumns = @JoinColumn(name = "user_id"))
    @Column(name = "role")
    private Set<String> roles;
    
    // Getters and Setters
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = <your-password>;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Set<String> getRoles() {
        return roles;
    }

    public void setRoles(Set<String> roles) {
        this.roles = roles;
    }
}
```

#### Data.java
```java
package com.example.springer.model;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "data")
public class Data {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(length = 1000)
    private String description;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
    
    // Getters and Setters
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }

    public User getUser() {
        return user;
    }

    public void setUser(User user) {
        this.user = user;
    }
}
```

### DTO (Data Transfer Objects)

#### UserDTO.java
```java
package com.example.springer.dto;

import java.util.Set;

public class UserDTO {
    private Long id;
    private String username;
    private String email;
    private Set<String> roles;
    
    // Getters and Setters
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Set<String> getRoles() {
        return roles;
    }

    public void setRoles(Set<String> roles) {
        this.roles = roles;
    }
}
```

#### MessageDTO.java
```java
package com.example.springer.dto;

import java.time.LocalDateTime;

public class MessageDTO {
    private String content;
    private String sender;
    private LocalDateTime timestamp;
    
    // Constructors
    public MessageDTO() {
    }
    
    public MessageDTO(String content, String sender) {
        this.content = content;
        this.sender = sender;
        this.timestamp = LocalDateTime.now();
    }
    
    // Getters and Setters
    public String getContent() {
        return content;
    }

    public void setContent(String content) {
        this.content = content;
    }

    public String getSender() {
        return sender;
    }

    public void setSender(String sender) {
        this.sender = sender;
    }

    public LocalDateTime getTimestamp() {
        return timestamp;
    }

    public void setTimestamp(LocalDateTime timestamp) {
        this.timestamp = timestamp;
    }
}
```

### Repositories

#### UserRepository.java
```java
package com.example.springer.repository;

import com.example.springer.model.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    boolean existsByEmail(String email);
}
```

#### DataRepository.java
```java
package com.example.springer.repository;

import com.example.springer.model.Data;
import com.example.springer.model.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface DataRepository extends JpaRepository<Data, Long> {
    List<Data> findByUser(User user);
    List<Data> findByNameContainingIgnoreCase(String name);
}
```

## Configuration

### application.properties
```properties
# Application
spring.application.name=springer
server.port=8080

# Database Configuration
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=springer;encrypt=true;trustServerCertificate=true
spring.datasource.username=sa
spring.datasource.password=<your-password>
spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver

# JPA/Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.SQLServerDialect

# Redis Configuration
spring.redis.host=localhost
spring.redis.port=6379
spring.redis.password=

# Session Configuration
spring.session.store-type=redis
spring.session.redis.namespace=springer:session
server.servlet.session.timeout=30m

# Kafka Configuration
spring.kafka.bootstrap-servers=localhost:9092
spring.kafka.consumer.group-id=springer-group
spring.kafka.consumer.auto-offset-reset=earliest

# WebSocket Configuration
spring.websocket.path=/ws

# Actuator
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=always

# Security
spring.security.user.name=admin
spring.security.user.password=<your-password>
```

### SecurityConfig.java
```java
package com.example.springer.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())  // Disable CSRF for WebSocket and API
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/", "/css/**", "/js/**").permitAll()
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/actuator/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(formLogin -> formLogin
                .loginPage("/login")
                .permitAll()
            )
            .logout(logout -> logout
                .permitAll()
            );
        
        return http.build();
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

### WebSocketConfig.java
```java
package com.example.springer.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
import org.springframework.web.socket.config.annotation.StompEndpointRegistry;
import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;

@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic");
        registry.setApplicationDestinationPrefixes("/app");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").withSockJS();
    }
}
```

### KafkaConfig.java
```java
package com.example.springer.config;

import com.example.springer.dto.MessageDTO;
import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.annotation.EnableKafka;
import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;
import org.springframework.kafka.core.*;
import org.springframework.kafka.support.serializer.JsonDeserializer;
import org.springframework.kafka.support.serializer.JsonSerializer;

import java.util.HashMap;
import java.util.Map;

@Configuration
@EnableKafka
public class KafkaConfig {

    @Value("${spring.kafka.bootstrap-servers}")
    private String bootstrapServers;

    @Value("${spring.kafka.consumer.group-id}")
    private String groupId;

    // Producer Configuration
    @Bean
    public ProducerFactory<String, MessageDTO> producerFactory() {
        Map<String, Object> configProps = new HashMap<>();
        configProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        configProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        configProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        return new DefaultKafkaProducerFactory<>(configProps);
    }

    @Bean
    public KafkaTemplate<String, MessageDTO> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }

    // Consumer Configuration
    @Bean
    public ConsumerFactory<String, MessageDTO> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        props.put(JsonDeserializer.TRUSTED_PACKAGES, "com.example.springer.dto");
        return new DefaultKafkaConsumerFactory<>(props, 
                new StringDeserializer(), 
                new JsonDeserializer<>(MessageDTO.class, false));
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, MessageDTO> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, MessageDTO> factory = 
            new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        return factory;
    }
}
```

### RedisConfig.java
```java
package com.example.springer.config;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.RedisStandaloneConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Value("${spring.redis.host}")
    private String redisHost;

    @Value("${spring.redis.port}")
    private int redisPort;

    @Value("${spring.redis.password}")
    private String redisPassword;

    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        RedisStandaloneConfiguration redisConfig = new RedisStandaloneConfiguration(redisHost, redisPort);
        if (redisPassword != null && !redisPassword.isEmpty()) {
            redisConfig.setPassword(redisPassword);
        }
        return new LettuceConnectionFactory(redisConfig);
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate() {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(redisConnectionFactory());
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());
        template.afterPropertiesSet();
        return template;
    }
}
```

### SessionConfig.java
```java
package com.example.springer.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.session.data.redis.config.annotation.web.http.EnableRedisHttpSession;
import org.springframework.session.web.http.CookieSerializer;
import org.springframework.session.web.http.DefaultCookieSerializer;

@Configuration
@EnableRedisHttpSession
public class SessionConfig {

    @Bean
    public CookieSerializer cookieSerializer() {
        DefaultCookieSerializer serializer = new DefaultCookieSerializer();
        serializer.setCookieName("SPRINGER-SESSION");
        serializer.setCookiePath("/");
        serializer.setCookieMaxAge(3600); // 1 hour
        serializer.setUseSecureCookie(false); // Set to true in production with HTTPS
        return serializer;
    }
}
```

## Services

### UserService.java
```java
package com.example.springer.service;

import com.example.springer.dto.UserDTO;
import com.example.springer.model.User;
import com.example.springer.repository.UserRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class UserService implements UserDetailsService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    @Autowired
    public UserService(UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        User user = userRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));
        
        return new org.springframework.security.core.userdetails.User(
                user.getUsername(),
                user.getPassword(),
                user.getRoles().stream()
                        .map(role -> new SimpleGrantedAuthority("ROLE_" + role))
                        .collect(Collectors.toList())
        );
    }

    public User registerUser(User user) {
        user.setPassword(passwordEncoder.encode(user.getPassword()));
        return userRepository.save(user);
    }

    public UserDTO getUserById(Long id) {
        User user = userRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("User not found"));
        return convertToDTO(user);
    }

    public List<UserDTO> getAllUsers() {
        return userRepository.findAll().stream()
                .map(this::convertToDTO)
                .collect(Collectors.toList());
    }

    private UserDTO convertToDTO(User user) {
        UserDTO dto = new UserDTO();
        dto.setId(user.getId());
        dto.setUsername(user.getUsername());
        dto.setEmail(user.getEmail());
        dto.setRoles(user.getRoles());
        return dto;
    }
}
```

### KafkaService.java
```java
package com.example.springer.service;

import com.example.springer.dto.MessageDTO;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.messaging.simp.SimpMessagingTemplate;
import org.springframework.stereotype.Service;

@Service
public class KafkaService {

    private static final String TOPIC = "springer-messages";
    private static final String WEBSOCKET_DESTINATION = "/topic/messages";

    private final KafkaTemplate<String, MessageDTO> kafkaTemplate;
    private final SimpMessagingTemplate messagingTemplate;

    @Autowired
    public KafkaService(KafkaTemplate<String, MessageDTO> kafkaTemplate, 
                        SimpMessagingTemplate messagingTemplate) {
        this.kafkaTemplate = kafkaTemplate;
        this.messagingTemplate = messagingTemplate;
    }

    public void sendMessage(MessageDTO message) {
        kafkaTemplate.send(TOPIC, message);
    }

    @KafkaListener(topics = TOPIC, groupId = "${spring.kafka.consumer.group-id}")
    public void listen(MessageDTO message) {
        System.out.println("Received message: " + message.getContent() + " from " + message.getSender());
        messagingTemplate.convertAndSend(WEBSOCKET_DESTINATION, message);
    }
}
```

### DataService.java
```java
package com.example.springer.service;

import com.example.springer.model.Data;
import com.example.springer.model.User;
import com.example.springer.repository.DataRepository;
import com.example.springer.repository.UserRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.TimeUnit;

@Service
public class DataService {

    private final DataRepository dataRepository;
    private final UserRepository userRepository;
    private final RedisTemplate<String, Object> redisTemplate;
    private static final String CACHE_KEY_PREFIX = "data:";

    @Autowired
    public DataService(DataRepository dataRepository, 
                      UserRepository userRepository,
                      RedisTemplate<String, Object> redisTemplate) {
        this.dataRepository = dataRepository;
        this.userRepository = userRepository;
        this.redisTemplate = redisTemplate;
    }

    public Data createData(Data data, String username) {
        User user = userRepository.findByUsername(username)
                .orElseThrow(() -> new RuntimeException("User not found"));
        
        data.setUser(user);
        data.setCreatedAt(LocalDateTime.now());
        return dataRepository.save(data);
    }

    public Optional<Data> getDataById(Long id) {
        String cacheKey = CACHE_KEY_PREFIX + id;
        
        // Try to get from cache first
        Data cachedData = (Data) redisTemplate.opsForValue().get(cacheKey);
        if (cachedData != null) {
            return Optional.of(cachedData);
        }
        
        // If not in cache, get from database
        Optional<Data> dataOptional = dataRepository.findById(id);
        
        // Cache the result if found
        dataOptional.ifPresent(data -> 
            redisTemplate.opsForValue().set(cacheKey, data, 1, TimeUnit.HOURS));
        
        return dataOptional;
    }

    public List<Data> getDataByUser(String username) {
        User user = userRepository.findByUsername(username)
                .orElseThrow(() -> new RuntimeException("User not found"));
        
        return dataRepository.findByUser(user);
    }

    public List<Data> searchData(String keyword) {
        return dataRepository.findByNameContainingIgnoreCase(keyword);
    }

    public void deleteData(Long id) {
        // Delete from cache
        redisTemplate.delete(CACHE_KEY_PREFIX + id);
        
        // Delete from database
        dataRepository.deleteById(id);
    }
}
```

## Controllers

### HomeController.java
```java
package com.example.springer.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class HomeController {

    @GetMapping("/")
    public String home() {
        return "index";
    }

    @GetMapping("/login")
    public String login() {
        return "login";
    }
}
```

### ApiController.java
```java
package com.example.springer.controller;

import com.example.springer.dto.UserDTO;
import com.example.springer.model.Data;
import com.example.springer.model.User;
import com.example.springer.service.DataService;
import com.example.springer.service.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;
import java.util.Set;

@RestController
@RequestMapping("/api")
public class ApiController {

    private final UserService userService;
    private final DataService dataService;

    @Autowired
    public ApiController(UserService userService, DataService dataService) {
        this.userService = userService;
        this.dataService = dataService;
    }

    // Public endpoints
    @PostMapping("/public/register")
    public ResponseEntity<UserDTO> registerUser(@RequestBody User user) {
        user.setRoles(Set.of("USER"));
        User savedUser = userService.registerUser(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(
            userService.getUserById(savedUser.getId())
        );
    }

    // Protected endpoints
    @GetMapping("/users")
    public ResponseEntity<List<UserDTO>> getAllUsers() {
        return ResponseEntity.ok(userService.getAllUsers());
    }
    
    @GetMapping("/data")
    public ResponseEntity<List<Data>> getUserData(Authentication authentication) {
        String username = authentication.getName();
        List<Data> userDataList = dataService.getDataByUser(username);
        return ResponseEntity.ok(userDataList);
    }
    
    @PostMapping("/data")
    public ResponseEntity<Data> createData(@RequestBody Data data, Authentication authentication) {
        String username = authentication.getName();
        Data savedData = dataService.createData(data, username);
        return ResponseEntity.status(HttpStatus.CREATED).body(savedData);
    }
    
    @GetMapping("/data/{id}")
    public ResponseEntity<Data> getDataById(@PathVariable Long id) {
        Optional<Data> data = dataService.getDataById(id);
        return
