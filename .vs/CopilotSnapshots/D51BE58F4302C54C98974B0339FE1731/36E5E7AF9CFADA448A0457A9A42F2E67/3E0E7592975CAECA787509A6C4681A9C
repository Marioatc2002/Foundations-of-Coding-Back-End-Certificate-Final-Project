/*
 create a console application where users can manage product stock. Users should be able to add new products, update stock, and remove products.
 
// The application should have the following features:
1. add Product: 
    -Add new products with a name, price, and quantit
    -Check if exist before adding, if exist add the quantity to the existing product
    -If the product does not exist, add it to the stock list.
2. Update Stock:
    -Update the stock quantity of an existing product.
    -If the product does not exist, display an appropriate message.
3. Remove Product:
    -Remove a product from the stock list.
    -If the product does not exist, display an appropriate message.
 */

inventory inv = new inventory();

while (true)
{
    Console.WriteLine("Product Stock Management");
    Console.WriteLine("1. Add Product");
    Console.WriteLine("2. Update Stock");
    Console.WriteLine("3. Remove Product");
    Console.WriteLine("4. Exit");
    Console.Write("Select an option: ");
    
    string option = Console.ReadLine();
    
    switch (option)
    {
        case "1":
            inv.AddProduct();
            break;
        case "2":
            inv.UpdateStock();
            break;
        case "3":
            inv.RemoveProduct();
            break;
        case "4":
            return;
        default:
            Console.WriteLine("Invalid option. Please try again.");
            break;
    }
}

class inventory
{
    List<string> products = new List<string>();
    List<string> stock = new List<string>();

    public void AddProduct()
    {
        Console.Write("Enter product name: ");
        string name = Console.ReadLine();
        Console.Write("Enter product price: ");
        decimal price;
        if (!decimal.TryParse(Console.ReadLine(), out price) || price < 0)
        {
            Console.WriteLine("Price cannot be negative, or text. Product not added.");
            return;
        }
        Console.Write("Enter product quantity: ");
        if (!int.TryParse(Console.ReadLine(), out int quantity) || quantity < 0)
        {
            Console.WriteLine("Quantity cannot be negative, or text. Product not added.");
            return;
        }
        
        if (products.Contains(name))
        {
            int index = products.IndexOf(name);
            stock[index] = (int.Parse(stock[index]) + quantity).ToString();
            Console.WriteLine("Product already exists. Quantity updated.");
        }
        else
        {
            products.Add(name);
            stock.Add(quantity.ToString());
            Console.WriteLine("Product added successfully.");
        }
    }

    public void UpdateStock()
    {
        Console.Write("Enter product name: ");
        string name = Console.ReadLine();

        if (products.Contains(name))
        {
            Console.Write("Enter new quantity: ");
            if (!int.TryParse(Console.ReadLine(), out int quantity) || quantity < 0)
            {
                Console.WriteLine("Quantity cannot be negative, or text. Stock not updated.");
                return;
            }

            int index = products.IndexOf(name);
            stock[index] = quantity.ToString();
            Console.WriteLine("Stock updated successfully.");
        }
        else
        {
            Console.WriteLine("Product does not exist.");
        }
    }

    public void RemoveProduct()
    {
        Console.Write("Enter product name: ");
        string name = Console.ReadLine();

        if (products.Contains(name))
        {
            int index = products.IndexOf(name);
            products.RemoveAt(index);
            stock.RemoveAt(index);
            Console.WriteLine("Product removed successfully.");
        }
        else
        {
            Console.WriteLine("Product does not exist.");
        }
    }
}



