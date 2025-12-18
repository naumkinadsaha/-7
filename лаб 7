Console.WriteLine("Введите количество строк");
int a = Convert.ToInt32(Console.ReadLine());
Console.WriteLine("Введите количество столбцов");
int b = Convert.ToInt32(Console.ReadLine());
int[,] arr = new int[a, b];
for (int i = 0; i < a; i++)
{
    for (int j = 0; j < b; j++)
    {
        Console.WriteLine($"Введите {i + 1} {j + 1} элемент ");
        arr[i, j] = Convert.ToInt32(Console.ReadLine());
    }
}

int min = arr[0, 0];
for (int i = 0; i < a; i++)
{
    for (int j = 0; j < b; j++)
    {
        if (min > arr[i, j])
        {
            min = arr[i, j];
        }
    }
}

int max = arr[0, 0];
for (int i = 0; i < a; i++)
{
    for (int j = 0; j < b; j++)
    {
        if (max < arr[i, j])
        {
            max = arr[i, j];
        }
    }
}

Console.WriteLine($"Минимальный элемент: {min} ");
Console.WriteLine($"Максимальный элемент: {max} ");