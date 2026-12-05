# Smart-Expense-Detective
import java.util.ArrayList;
import java.util.Scanner;

class Expense {
    private String category;
    private double amount;
    private String description;

    public Expense(String category, double amount,
                   String description) {
        this.category = category;
        this.amount = amount;
        this.description = description;
    }

    public double getAmount() {
        return amount;
    }

    public String getCategory() {
        return category;
    }

    public void display() {
        System.out.println(category + " | Rs. " +
                amount + " | " + description);
    }
}

class ExpenseManager {
    private ArrayList<Expense> expenses =
            new ArrayList<>();

    private double income = 0;
    private double budget = 0;

    public void addIncome(double amount) {
        if (amount > 0) {
            income += amount;
            System.out.println("Income added successfully!");
        } else {
            System.out.println("Invalid amount!");
        }
    }

    public void addExpense(String category,
                           double amount,
                           String description) {
        if (amount <= 0 || amount > getBalance()) {
            System.out.println("Invalid amount or insufficient balance!");
            return;
        }

        expenses.add(new Expense(category, amount, description));
        System.out.println("Expense added successfully!");
    }

    public double getTotalExpense() {
        double total = 0;

        for (Expense e : expenses) {
            total += e.getAmount();
        }

        return total;
    }

    public double getBalance() {
        return income - getTotalExpense();
    }

    public void setBudget(double amount) {
        if (amount > 0) {
            budget = amount;
            System.out.println("Budget set successfully!");
        } else {
            System.out.println("Invalid budget!");
        }
    }

    public void showExpenses() {
        if (expenses.isEmpty()) {
            System.out.println("No expenses found.");
            return;
        }

        for (Expense e : expenses) {
            e.display();
        }
    }

    public void showReport() {
        System.out.println("\n===== EXPENSE REPORT =====");
        System.out.println("Total Income: Rs. " + income);
        System.out.println("Total Expense: Rs. " +
                getTotalExpense());
        System.out.println("Remaining Balance: Rs. " +
                getBalance());

        if (budget > 0) {
            System.out.println("Monthly Budget: Rs. " + budget);

            if (getTotalExpense() > budget) {
                System.out.println("WARNING: Budget exceeded!");
            } else {
                System.out.println("You are within your budget.");
            }
        }
    }
}

public class SmartExpenseDetective {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        ExpenseManager manager = new ExpenseManager();

        int choice;

        do {
            System.out.println("\n==============================");
            System.out.println("   SMART EXPENSE DETECTIVE");
            System.out.println("==============================");
            System.out.println("1. Add Income");
            System.out.println("2. Add Expense");
            System.out.println("3. View Expenses");
            System.out.println("4. Check Balance");
            System.out.println("5. Set Budget");
            System.out.println("6. Monthly Report");
            System.out.println("7. Exit");
            System.out.print("Enter choice: ");

            choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {

                case 1:
                    System.out.print("Enter income: ");
                    double income = sc.nextDouble();
                    manager.addIncome(income);
                    break;

                case 2:
                    System.out.print("Enter category: ");
                    String category = sc.nextLine();

                    System.out.print("Enter amount: ");
                    double amount = sc.nextDouble();
                    sc.nextLine();

                    System.out.print("Enter description: ");
                    String description = sc.nextLine();

                    manager.addExpense(
                            category, amount, description);
                    break;

                case 3:
                    manager.showExpenses();
                    break;

                case 4:
                    System.out.println("Balance: Rs. " +
                            manager.getBalance());
                    break;

                case 5:
                    System.out.print("Enter monthly budget: ");
                    double budget = sc.nextDouble();
                    manager.setBudget(budget);
                    break;

                case 6:
                    manager.showReport();
                    break;

                case 7:
                    System.out.println("Thank you for using Smart Expense Detective!");
                    break;

                default:
                    System.out.println("Invalid choice!");
            }

        } while (choice != 7);

        sc.close();
    }
}
