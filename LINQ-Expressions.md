LINQ (Language-Integrated Query) is a feature of the C# programming language that makes it easy to ask questions about data. It allows you to query data from different sources such as collections (lists or arrays), databases, XML documents, and more. You can use LINQ to perform various operations on this data, such as filtering, sorting, grouping, and projecting.

LINQ expressions are written in C# code and provide a way to express queries using a fluent and declarative syntax. This syntax is easy to read and understand because it focuses on what data should be retrieved, rather than how it should be retrieved. With LINQ, you can chain together different operations to build complex queries that are concise and readable.

Loops, on the other hand, are used to iterate over collections of data and perform a specific action for each element in the collection. For example, you might use a loop to add up all the numbers in an array or find the largest number in a list. Loops are simple and straightforward, but they can be limited when you need to perform more complex operations on data.

The advantages of using LINQ over loops are that it allows you to write code that is easier to read and maintain, especially when dealing with complex data queries. LINQ queries are also usually more concise than equivalent loop-based code, making them faster to write and debug. However, loops are still useful when you need to perform simple tasks or when you need to iterate over data in a specific order.

One of the main advantages of LINQ expressions over loops is their ability to improve code readability and reduce the amount of boilerplate code needed to perform complex operations on data. For example, consider the following loop that sums up the even numbers in an array:  

```C#
int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
int sum = 0;
for (int i = 0; i < numbers.Length; i++)
{
    if (numbers[i] % 2 == 0)
    {
        sum += numbers[i];
    }
}
Notification.Show(sum.ToString());
```  

![image](https://user-images.githubusercontent.com/126190439/230715885-976ae528-b437-4d9b-95d8-9533d6ebc7d4.png)  

Using a LINQ expression, we can accomplish the same task with much less code:  

```C#
int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
int sum = numbers.Where(n => n % 2 == 0).Sum();
Notification.Show(sum.ToString());
```

![image](https://user-images.githubusercontent.com/126190439/230715906-2edd256e-2f10-40dc-ad9c-54db3c4f0ef6.png)  

You can learn more about LINQ-Expressions here [LINQ](https://learn.microsoft.com/en-us/dotnet/csharp/linq/)  

# Add Cash by CashHash with LINQ
We'll use a few different LINQ-Expressions in this section, to iterate over an **Enum Array** convert it to a List and perform queries on this List.  

## The Service
1. **Update** your **IPlayerService.cs Interface** with the following  

```C#
    event EventHandler<CashHash> AddCashRequested;
    void RequestCashResult(CashHash cashHash);
```  

2. **Implement** the interface in the **PlayerService.cs**  

```C#
    /// <summary>
    ///     An event that is invoked when the RequestCashResult is called.
    /// </summary>
    public event EventHandler<CashHash> AddCashRequested;

    /// <summary>
    ///     A method that invokes the `ÀddCashRequested` event.
    /// </summary>
    /// <param name="cashHash">The hash to get the Cash Amount from.</param>
    public void RequestCashResult(CashHash cashHash)
    {
        AddCashRequested?.Invoke(this, cashHash);
    }
```  

### Code Breakdown

## The Menu  

### The Code

### Code Breakdown

## The Script

### The Code

### Code Breakdown

## Conclusion