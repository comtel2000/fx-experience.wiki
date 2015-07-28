**Sample Usage:**

```java
public class JavaFXKeyboardTest extends Application {

	private static KeyBoardPopup popup;

	@Override
	public void start(Stage stage) throws Exception {
		stage.setTitle("FX Keyboard (" + System.getProperty("javafx.runtime.version") + ")");

		// load fxml resource
		Parent root = FXMLLoader.load(getClass().getResource("TestArea.fxml"));
		Scene scene = new Scene(root);

		popup = KeyBoardPopupBuilder.create()
				// initial keyboard scale
				.initScale(0.9)
				// path to your customized keyboard layouts
				.layerPath(Paths.get("numblock"))
				// choose your prefered startup locale
				.initLocale(Locale.ENGLISH)
				// choose swing or javafx keyboard controller
				.addIRobot(new FXRobotHandler())
				// customized css style
				.style(getClass().getResource("blue.css").toExternalForm())
				.build();

		popup.getKeyBoard().setOnKeyboardCloseButton(e -> popup.setVisible(false));
		popup.addDoubleClickEventFilter(stage);
		popup.addFocusListener(scene);
		
		popup.setAutoFix(true);

		stage.setScene(scene);
		popup.show(stage);
		stage.show();

	}

	public static void openKeyboard(){
		popup.setVisible(true);
	}
	
	public static void closeKeyboard(){
		popup.setVisible(false);
	}
	
	public static void main(String[] args) {
		launch(args);
	}

}
```