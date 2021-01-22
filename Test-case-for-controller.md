```


@ExtendWith(SpringExtension.class)
@WebMvcTest(className.class)

```

add mvc autowiring

```
  @Autowired private MockMvc mvc;

```
add @MockBean for other dependent services