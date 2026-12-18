# IDE-
import javax.swing.*;
import javax.swing.event.*;
import java.awt.*;
import java.io.*;
import java.nio.charset.Charset;
import java.nio.file.*;

public class GuiIDE {

    // 원래 FileReader/FileWriter가 쓰던 기본 인코딩을 그대로 유지
    private static final Charset CS = Charset.defaultCharset();

    private final JTextField openField = new JTextField(14), saveField = new JTextField(14);
    private final JTextArea editor = new JTextArea(), result = new JTextArea();
    private final JLabel status = new JLabel();
    private String file, compileStatus = "-", errorText;
    private boolean modified;

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Java Term Project - 2 : GUI IDE");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setContentPane(new GuiIDE().build());
            frame.setSize(700, 700);
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
        });
    }

    // ---------- UI 구성 ----------

    /** 이벤트 3개짜리 DocumentListener를 람다로 쓰기 위한 도우미 인터페이스 */
    interface OnChange extends DocumentListener {
        void update();
        default void insertUpdate(DocumentEvent e)  { update(); }
        default void removeUpdate(DocumentEvent e)  { update(); }
        default void changedUpdate(DocumentEvent e) { update(); }
    }

    JButton button(String text, Runnable action) {
        JButton b = new JButton(text);
        b.addActionListener(e -> action.run());
        return b;
    }

    JPanel flow(Component... items) {
        JPanel p = new JPanel(new FlowLayout(FlowLayout.LEFT));
        for (Component c : items) p.add(c);
        return p;
    }

    JPanel build() {
        Font font = new Font(Font.MONOSPACED, Font.PLAIN, 13);
        editor.setFont(font);
        result.setFont(font);
        result.setEditable(false);
        status.setBorder(BorderFactory.createEtchedBorder());
        editor.getDocument().addDocumentListener((OnChange) () -> {
            modified = true;
            updateStatus();
        });

        JPanel top = flow(new JLabel("Open File:"), openField, button("Open", this::doOpen),
                          new JLabel("Save File:"), saveField, button("Save", this::doSave));
        JPanel buttons = flow(button("Compile", this::doCompile), button("Save Errors", this::doSaveErrors),
                              button("Delete", this::doDelete), button("Clear", this::doClear));

        JPanel bottom = new JPanel(new BorderLayout());
        bottom.add(buttons, BorderLayout.NORTH);
        bottom.add(new JScrollPane(result), BorderLayout.CENTER);

        JSplitPane split = new JSplitPane(JSplitPane.VERTICAL_SPLIT, new JScrollPane(editor), bottom);
        split.setResizeWeight(0.6);
        split.setDividerLocation(330);

        JPanel root = new JPanel(new BorderLayout());
        root.add(top, BorderLayout.NORTH);
        root.add(split, BorderLayout.CENTER);
        root.add(status, BorderLayout.SOUTH);
        updateStatus();
        return root;
    }

    // ---------- 상태 관리 ----------

    void updateStatus() {
        String text = editor.getText();
        int lines = text.isEmpty() ? 0 : editor.getLineCount() - (text.endsWith("\n") ? 1 : 0);
        String name = (file == null) ? "No File" : "File: " + new File(file).getName();
        status.setText(name + " | Lines: " + lines + " | Compile: " + compileStatus);
    }

    void show(String message) {
        result.setText(message);
        result.setCaretPosition(0);
    }

    /** 현재 파일을 바꾸고 수정/컴파일 상태를 초기화 */
    void state(String newFile) {
        file = newFile;
        modified = false;
        compileStatus = "-";
        errorText = null;
        updateStatus();
    }

    // ---------- 버튼 기능 ----------

    void doOpen() {
        String name = openField.getText().trim();
        if (!new File(name).isFile()) {
            show("Error: file not found - " + name);
            return;
        }
        try {
            editor.setText(Files.readString(Path.of(name), CS));
            editor.setCaretPosition(0);
        } catch (IOException e) {
            show("Error: cannot open file - " + e.getMessage());
            return;
        }
        state(name);
        show("opened successfully - " + name);
    }

    void doSave() {
        String name = saveField.getText().trim();
        if (name.isEmpty()) {
            name = file;
        } else if (new File(name).exists()) {
            show("Error: file already exists - " + name);
            return;
        }
        if (name == null) {
            show("Error: no file name");
            return;
        }
        try {
            Files.writeString(Path.of(name), editor.getText(), CS);
        } catch (IOException e) {
            show("Error: cannot save file - " + e.getMessage());
            return;
        }
        state(name);
        show("saved successfully - " + name);
    }

    void doCompile() {
        if (file == null || !file.endsWith(".java")) {
            show("Error: open or save a .java file first");
            return;
        }
        String warning = modified ? "Warning: unsaved changes - the saved file is compiled (press Save first)\n\n" : "";
        String output;
        int exitCode;
        try {
            Process p = new ProcessBuilder("javac", file).redirectErrorStream(true).start();
            Charset cs = Charset.forName(System.getProperty("native.encoding", "UTF-8"));
            output = new String(p.getInputStream().readAllBytes(), cs).replace("\r\n", "\n");
            exitCode = p.waitFor();
        } catch (Exception e) {
            show("Error: cannot run javac - " + e.getMessage());
            return;
        }

        if (exitCode == 0) {
            compileStatus = "Success";
            errorText = null;
            show(warning + "compiled successfully - " + file);
        } else {
            errorText = output;
            int count = countErrors(output);
            compileStatus = (count == 0) ? "Failed" : count + (count == 1 ? " error" : " errors");
            show(warning + output);
        }
        updateStatus();
    }

    int countErrors(String output) {
        return (int) output.lines()
                .filter(line -> line.contains(".java:") && (line.contains(": error:") || line.contains(": 오류:")))
                .count();
    }

    void doSaveErrors() {
        if (errorText == null) {
            show("Error: no compile errors to save");
            return;
        }
        try {
            Files.writeString(Path.of(file + ".error"), errorText, CS);
            show("errors saved - " + file + ".error");
        } catch (IOException e) {
            show("Error: cannot save errors - " + e.getMessage());
        }
    }

    void doDelete() {
        if (file == null) {
            show("Error: no file to delete");
            return;
        }
        int answer = JOptionPane.showConfirmDialog(status, "Delete " + file + " ?", "Delete", JOptionPane.YES_NO_OPTION);
        if (answer != JOptionPane.YES_OPTION) {
            show("delete canceled - " + file);
        } else if (new File(file).delete()) {
            show("deleted successfully - " + file);
            state(null);
        } else {
            show("Error: cannot delete file - " + file);
        }
    }

    void doClear() {
        openField.setText("");
        saveField.setText("");
        editor.setText("");
        result.setText("");
        state(null);
    }
}
