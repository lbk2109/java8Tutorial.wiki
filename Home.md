# 학습목표
자바8 버전의 추가기능 학습
------------------------
## 1. 인덱스
* 1.Java 8 Lambda : Comparator example
* 2.Java 8 forEach examples
* 3.Java 8 Streams filter examples
* 4.Java 8 Streams map() examples
* 5.Java 8 – Stream Collectors groupingBy examples
* 6.Java 8 – Filter a null value from a Stream
* 7.Java 8 – Convert a Stream to List
* 8.Java – How to convert Array to Stream
* 9.Java – Stream has already been operated upon or closed
* 10.Java 8 – How to sort a Map
* 11.Java 8 – Convert List to Map
* 12.Java 8 – Filter a Map examples
* 13.Java 8 flatMap example
* 14.Java 8 – Convert Map to List
* 15.Java 8 Optional In Depth
* 16.Java – Generate random integers in a range
* 17.Java 8 – StringJoiner example
* 18.Java 8 Stream – Read a file line by line
* 19.Java – How to join Arrays
* 20.Java – How to convert String to Char Array
* 21.Java – How to convert a primitive Array to List
* 22.Java 8 – Math Exact examples
-----------------------------------------------------------
-----------------------------------------------------------
## 2. 상세설명
### 1. Java 8 Lambda : Comparator example
----------------------------------
람다식을 사용하여 List를 나이 순으로 정렬한후 출력한다.

```
class Developer {
	String name;
	BigDecimal salary;
	int age;
	public Developer(String name, BigDecimal salary, int age) {
		super();
		this.name = name;
		this.salary = salary;
		this.age = age;
	}
	public int getAge() {
		return age;
	}
  :
}  
```
```
 List<Developer> listDevs = getDevelopers();

 System.out.println("Before Sort");
 listDevs.forEach((developer) -> System.out.println(developer));

 System.out.println("After Sort");
 listDevs.sort((Developer o1, Developer o2) -> o1.getAge() - o2.getAge());
 listDevs.forEach((developer) -> System.out.println(developer));
```
실행결과
```
1. Java 8 Lambda : Comparator example
Before Sort
[mkyong,70000,33]
[alvin,80000,20]
[jason,100000,10]
[iris,170000,55]

After Sort
[jason,100000,10]
[alvin,80000,20]
[mkyong,70000,33]
[iris,170000,55]
```

### 2.Java 8 forEach examples
----------------------------------
List,Map을 자바8이전과 비교, 각각의 Entry를 필요시 Filtering하여 람다식으로 출력
