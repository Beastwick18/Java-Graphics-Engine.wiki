# Prerequisites
Make sure the jar library is imported

# Create your first class
Create a class that extends `Screen`
####
Make sure `import com.engine.Engine` and `import static com.engine.Engine.*` is called
####
Make your main method and create a new Engine instance. Pass in a new instance of your class, the width, the height, and the title
####
Make sure all the required methods are declared
####
It should look like this
####
```
    public class MyClass extends Screen {
        public void init() {
            // initialize
        }
        public void tick() {
            // Called 60 times per second
        }
        public void render(Graphics2D g) {
            // Renders to the screen
        }
        public static void main() {
            Engine e = new Engine(new MyClass(), 1280,720,"Title");
            e.start();
        }
    }
```