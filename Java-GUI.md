## Java GUI Listeners

| Listener Interface         | Commonly Used Components                                                  | Typical Use Case                                       |
|---------------------------|---------------------------------------------------------------------------|--------------------------------------------------------|
| **ActionListener**         | `JButton`, `JMenuItem`, `JCheckBox`, `JRadioButton`, `JComboBox`, `JTextField` | Button clicks, item selection, enter key              |
| **KeyListener**            | `JTextField`, `JTextArea`, `JPanel`, `JFrame`                             | Typing, shortcuts, key detection                      |
| **MouseListener**          | `JPanel`, `JLabel`, `JButton`, custom components                          | Click, press, enter, exit events                      |
| **MouseMotionListener**    | `JPanel`, custom drawing areas                                            | Cursor movement, dragging                             |
| **MouseWheelListener**     | `JScrollPane`, `JPanel`, custom scrollable components                     | Mouse wheel scrolling, zooming                        |
| **ComponentListener**      | `JFrame`, `JPanel`, any `Component`                                       | Resize, move, show, hide                              |
| **ContainerListener**      | `JPanel`, `JFrame`, `JLayeredPane`                                        | Component added/removed from containers               |
| **FocusListener**          | `JTextField`, `JComboBox`, `JTextArea`                                    | Input focus gain/loss                                 |
| **HierarchyListener**      | Any `Component`                                                           | Parent/ancestor changes in component tree             |
| **HierarchyBoundsListener**| `JComponent`, `JPanel`                                                    | Moved/resized in component tree                       |
| **WindowListener**         | `JFrame`, `JDialog`                                                       | Open, close, iconify, activate window                 |
| **WindowFocusListener**    | `JFrame`, `JDialog`                                                       | Window focus gain/loss                                |
| **WindowStateListener**    | `JFrame`                                                                  | Maximize, minimize, restore state                     |
| **ItemListener**           | `JCheckBox`, `JRadioButton`, `JComboBox`                                  | Selection toggle or item change                       |
| **ChangeListener**         | `JSlider`, `JSpinner`, `JProgressBar`, `JTabbedPane`, `JToggleButton`     | Value or state change                                 |
| **AdjustmentListener**     | `JScrollBar`                                                              | Scrollbar position changes                            |
| **InputMethodListener**    | `JTextField`, `JTextArea`, other text inputs                              | IME (Input Method Editor) composition events          |
