# LAB-7
KRUTHI.N
NNM24IS112
// Q1: Producer–Consumer Notice Board System using Threads

class MessageBoard {
    private String message;
    private boolean hasMessage = false;

    // Producer puts message
    public synchronized void put(String msg) {
        while (hasMessage) {
            try {
                wait(); // wait until old message is consumed
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
        message = msg;
        hasMessage = true;
        System.out.println("Producer sends: " + msg);
        notify(); // notify the consumer
    }

    // Consumer gets message
    public synchronized String get() {
        while (!hasMessage) {
            try {
                wait(); // wait until new message is produced
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
        String msg = message;
        hasMessage = false;
        notify(); // notify the producer
        return msg;
    }
}

// Producer thread
class Producer extends Thread {
    private MessageBoard board;

    public Producer(MessageBoard b) {
        this.board = b;
    }

    public void run() {
        String msgs[] = {
            "Exam on Monday",
            "Holiday on Tuesday",
            "Workshop on Wednesday"
        };

        for (String msg : msgs) {
            board.put(msg);
            try {
                Thread.sleep(1000); // simulate delay
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
        board.put("DONE"); // signal end of messages
    }
}

// Consumer thread
class Consumer extends Thread {
    private MessageBoard board;

    public Consumer(MessageBoard b) {
        this.board = b;
    }

    public void run() {
        String msg;
        while (!(msg = board.get()).equals("DONE")) {
            System.out.println("Consumer reads: " + msg);
        }
    }
}

// Main class
public class ProducerConsumerDemo {
    public static void main(String[] args) throws InterruptedException {
        MessageBoard board = new MessageBoard();
        Producer p = new Producer(board);
        Consumer c = new Consumer(board);

        p.start();
        c.start();

        p.join();
        c.join();
    }
}
