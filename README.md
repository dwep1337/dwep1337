```java
public record Developer(
        String name,
        String role,
        int yearsCoding,
        List<String> languages,
        List<String> frameworks,
        List<String> tools
) {

    public static Developer dwep() {
        return new Developer(
                "Anderson Henrique",
                "Backend Developer",
                Year.now().getValue() - 2021,
                List.of("Java", "TypeScript", "PHP"),
                List.of("Spring Boot", "NestJS", "Fastify"),
                List.of("Linux", "Docker", "Git")
        );
    }
}
```
