import java.util.Scanner;

public class SimpleVotingSystem {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        // Candidates
        String[] candidates = { "Alice", "Bob", "Charlie" };
        int[] votes = new int[candidates.length];
        
        System.out.println("Welcome to the Voting System!");
        System.out.println("Candidates:");
        for (int i = 0; i < candidates.length; i++) {
            System.out.println((i + 1) + ". " + candidates[i]);
        }

        System.out.println("Enter number of voters:");
        int n = scanner.nextInt();

        // Take votes
        for (int i = 0; i < n; i++) {
            System.out.print("Voter " + (i + 1) + ", enter candidate number: ");
            int choice = scanner.nextInt();
            if (choice >= 1 && choice <= candidates.length) {
                votes[choice - 1]++;
            } else {
                System.out.println("Invalid choice, skipping vote.");
            }
        }

        // Print results
        System.out.println("\nVoting Results:");
        for (int i = 0; i < candidates.length; i++) {
            System.out.println(candidates[i] + ": " + votes[i] + " votes");
        }

        // Find winner
        int maxVotes = -1;
        int winnerIndex = -1;
        for (int i = 0; i < votes.length; i++) {
            if (votes[i] > maxVotes) {
                maxVotes = votes[i];
                winnerIndex = i;
            }
        }

        System.out.println("\nWinner: " + candidates[winnerIndex]);
        scanner.close();
    }
}

//OUTPUT

Welcome to the Voting System!
Candidates:
1. Alice
2. Bob
3. Charlie
Enter number of voters:
3
Voter 1, enter candidate number: 1
Voter 2, enter candidate number: 1
Voter 3, enter candidate number: 3

Voting Results:
Alice: 2 votes
Bob: 0 votes
Charlie: 1 votes

Winner: Alice
