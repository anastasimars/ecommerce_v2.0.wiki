<center>

# Documentacja ecommerce_v2.0

</center>


## **Testy jednostkowe**
### **Nazewnictwo metod testowych:**

*Dobra praktyka: Nazwa testu powinna jasno komunikować jego cel*

<div style="text-align: justify;>
Nazwy metod testowych budujemy w trzech częściach:

W naszym projekcie nazwa metody będzie składała się z trzech części oddzielonych znakiem podkreślenia:

1. Faktyczna nazwa metody z serwisu - np. addItemToCart
2. Warunek początkowy - opisuje stan przed wykonaniem testu, np. whenProductDoesNotExist
3. Oczekiwany rezultat - np. shouldAddNewProduct

Przykład pełnej nazwy metody testowej:

``` 
@Test
void addItemToCart_whenProductDoesNotExist_shouldAddNewProduct() 
```

### **Struktura testu:**
Sam test piszemy w formacie:

- // given – przygotowujemy dane wejściowe potrzebne do testu.
- // when – tworzymy mocki i wywołujemy metodę, którą testujemy.
- // then – piszemy asercje, aby sprawdzić, czy wynik spełnia nasze oczekiwania.

Używamy też adnotacji @DisplayName dla lepszej czytelności, np.: @DisplayName("should add a new cart product") – opisuje, co test powinien osiągnąć. 
```
    @Test
    @DisplayName("should add a new cart product")
    void addItemToCart_whenProductDoesNotExist_shouldAddNewProduct() {
        //given
        //when
        //then
    }
```

W Spocku  np. jest jeszcze prościej – nie musimy robić sygnatury metody. Możemy napisać test tak:

``` 
def "should add a new cart product"() {
    // zawartość testu
} 
```

### **Jak mockować serwisy:**
Aby symulować zachowanie zależności w testach, używamy mocków. Dzięki nim możemy testować naszą logikę bez faktycznego wywoływania metod innych serwisów. 

**@Mock** tworzy sztuczne obiekty dla serwisów, które będą symulować ich zachowanie.

**@InjectMocks** wstrzykuje mocki do testowanej klasy (CartServiceImpl), dzięki czemu nasz testowany obiekt będzie używał mockowanych serwisów zamiast prawdziwych.

Przykład kodu: 
``` 
@Mock
private DataCartService dataCartServiceMock;

@Mock
private DataProductService dataProductServiceMock;

@InjectMocks
private CartServiceImpl cartSuT; 

```

Dodaj nad klasą **@ExtendWith(MockitoExtension.class)**, żeby automatycznie zainicjalizować mocki.

```
@ExtendWith(MockitoExtension.class)
class CartServiceImplTest {}
```


### **Stubs:**
Stubowanie polega na ustawieniu sztucznych wyników dla metod, bez faktycznego wywoływania ich logiki. 

Przy pomocy mocków możemy definiować, jakie wartości (**stubs**) mają być zwracane przez określone metody w zależności od scenariusza. Używamy do tego `when(...).thenReturn(...)`. 

Przykład:
```
when(dataCartServiceMock.getCartByTechnicalId(PREPARED_CART_UUID))
    .thenReturn(givenCartEntity);

 ```
 **when(...)** – wskazujemy metodę mockowanego serwisu, która powinna zwracać określony wynik.
**.thenReturn(...)** – definiujemy, co metoda powinna zwrócić, gdy zostanie wywołana. 

###  Metody @BeforeEach, @BeforeAll, @AfterAll:

**@BeforeEach** – ta metoda jest uruchamiana przed każdym testem. Możemy w niej ustawić wspólne dane testowe lub inicjalizować obiekty potrzebne do każdego testu. Przed każdym uruchomieniem testu dane zostaną stworzone od nowa. Przykład: 

``` 
  @BeforeEach
    void setUp() {
        // kod, który będzie uruchomiony przed każdym testem
    } 
```
**@BeforeAll** – ta metoda jest uruchamiana raz, przed wszystkimi testami. Możemy ją wykorzystać do ustawienia zasobów globalnych, np. inicjalizacji statycznych zasobów, które będą używane we wszystkich testach. Musi być oznaczona jako static. Przykład:

```
@BeforeAll
static void initAll() {
    // kod, który będzie uruchomiony raz, przed wszystkimi testami
}
```
**@AfterAll** – ta metoda jest uruchamiana raz, po wykonaniu wszystkich testów. Przydaje się do zwalniania zasobów lub porządkowania po zakończeniu testów. Przykład:

``` 
@AfterAll
static void tearDownAll() {
    // kod, który będzie uruchomiony raz, po wszystkich testach
}
```

### **Asercje:** 
Asercje służą do sprawdzania, czy wynik testu jest zgodny z oczekiwaniami. Przykład:

```
verify(dataCartServiceMock).saveCart(givenCartEntity);
CartProductEntity cartProduct = getCartProductEntity(givenCartEntity, givenProductEntity).get();
assertEquals(EXPECTED_QUANTITY_FOR_CART_PRODUCT_ENTITY, cartProduct.getQuantity());

``` 
`verify(...)` – sprawdza, czy dana metoda (saveCart) została wywołana z określonym argumentem (givenCartEntity).
`assertEquals(...)` – sprawdza, czy oczekiwana wartość (`EXPECTED_QUANTITY_FOR_CART_PRODUCT_ENTITY`) jest równa faktycznej wartości (`cartProduct.getQuantity()`).

### **Parametryzowane testy:**
Parametryzowane testy umożliwiają przetestowanie tej samej logiki z różnymi zestawami danych wejściowych. 
Do parametryzowania testów w JUnit 5 używamy adnotacji **@ParameterizedTest** wraz z **@MethodSource**.

1. Zamiast standardowej metody testowej (`@Test`), używamy `@ParameterizedTest`.
2. Wskazujemy metodę statyczną, która dostarcza zestawy argumentów, `@MethodSource("provideDataForAddItemToCart")` – wskazuje na taką metodę provideDataForAddItemToCart.
3. Każdy `Arguments.of(...)` reprezentuje inny zestaw danych testowych

Przykład: 

```
@ParameterizedTest
@MethodSource("dataForAddItemToCart")
void addItemToCart_shouldHandleDifferentScenarios(String givenCartId, String givenProductId){
    // zawartość testu
}

// metoda dostarczająca zestawy danych do testu
private static Stream<Arguments> provideDataForAddItemToCart() {
        return Stream.of(
            Arguments.of("cart-1", "product-1"), 
            Arguments.of("cart-1", "product-1",)  
        );
    }
                                        
```

</div>
