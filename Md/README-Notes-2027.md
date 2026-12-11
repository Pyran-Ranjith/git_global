# README-Notes-2027
+94 78 467 7660 Kan Nisha
## Table of Contents

- [Delete Permenetly, without moving to Trash](#0001)
- [Xampp MySQL shutdown unexpectedly](#0002)
- [Favicon How to set](#0003)
- [Undefined variable '$conn'.intelephense(P1008) in vs-code editor](#0004)
- [Fatal error to user frendly alert](#0005)
- [Error handling mysqli_error($conn)](#0006)
- [Display All Session Variables (Loop)](#0007)
- [How to Download & Upgrade Office 2021 Free in Sinhala](#008)
- [Use your laptop as a monitor](#009)
- [Next](#000#)

---

<a id="0001"></a>

## Delete Permenetly, without moving to Trash

- To delete a file permanently without moving it to the Trash, you can use the following key strokes:
  - select the file or folder you want to delete on file-explorer
  - press `Cntrl + Shift + Delete` on your keyboard

---

<a id="0002"></a>

## Xampp MySQL shutdown unexpectedly

### Recover process

- Stop XAMPP and close the Control Panel completely.
  - stop mysql
  - stop xampp
  - press Quit button
- Ensure no mysqld.exe processes are running in Task Manager.
  - ctrl+Alt+Del /Task Manage
  - check xampp task running, if yes end that tssk
- Navigate to your XAMPP installation folder (e.g., C:\xampp\mysql\).
- Rename the data folder to data_old. This is your backup in case something goes wrong.
- Copy the backup folder and paste it in the same directory, renaming the copy to data. XAMPP includes a clean, default data folder here.
- Restore your databases from the old folder:
  - Open the data_old folder.
  - Copy all folders except
    - mysql
    - performance_schema
    - phpmyadmin
    - and paste them into the new data folder, press overwriting the existing one if asked for db.opt.
  - Copy the ibdata1 file from data_old and paste it into the new data folder, press overwriting the existing one if asked.
- Restart the machine
- Start XAMPP as Administrator (right-click the icon and select "Run as administrator") and start

---

<a id="0003"></a>

## Favicon How to set

Glad to hear it's working now! The issue was simply the file type mismatch—`restaurant.png` was a **PNG** file, and the `shortcut icon` link with `type="image/png"` (or an empty `type`) is the most universally supported method.

For your **Personal Management System**, you have several excellent free resources for downloading a **"user.png"** or similar profile icon.

### Some browsers don't support SVG favicons, This is how to fix it:

- say we want to use `droplet-half.svg` as favicon, but some browsers don't support it, so we need to convert it to `droplet-half.png` and use it as favicon.
  - Go to: https://icons.getbootstrap.com/icons/droplet-half/
  - download the `droplet-half.svg` file
  - Go to: https://favicon.io/favicon-converter/
  - upload the `droplet-half.svg` file and convert it to `droplet-half.png` file or.ico file

```html
<!-- use the `droplet-half.ico ` file as favicon in your project. -->
<link
  rel="shortcut icon"
  href="../assets/images/favicon.ico"
  type="image/x-icon"
/>
<!-- use the `droplet-half.png ` file as favicon in your project. -->
<link
  rel="shortcut icon"
  href="../assets/images/droplet.png"
  type="image/png"
/>
```

### 📥 Where to Download User Icons

Here are the best free sites to grab a `user.png` or `avatar.png`:

- **IconScout**: Provides a free "User Profile Icon" available for download in **PNG, SVG, and ICO** formats. This is a great one-stop shop.
- **Icons8**: Offers a wide range of "User Profile" icons. You can download them directly as **PNG or SVG** files, and they even provide the HTML code for embedding.
- **Pixabay**: This is where you likely got your restaurant icon. Search for "avatar" or "user silhouette" and you'll find high-quality **PNG** files that are free to use under the Pixabay Content License.
- **IconArchive**: A great library with many icon packs. You can find a "Profile Icon" and download it as a **PNG** in various sizes (from 48px up to 512px).
- **SVG Stack**: Specializes in free **SVG and PNG** icons. They have a "User Profile Icon" available under a Creative Commons license.

### 💡 A Quick Tip on Format

Since your `restaurant.png` worked, you can just look for a **`user.png`** or **`avatar.png`** on any of the sites above. When downloading, just make sure to select **PNG** as the format.

If you find an SVG file you like, you can easily convert it to PNG using a free online tool like **Favicon.io**, which can also generate the full icon package for you.

Would you like me to help you find a specific style of user icon, like a flat, minimalist, or 3D version?

---

<a id="0004"></a>

## Undefined variable '$conn'.intelephense(P1008) in vs-code editor

The Fix: Add a @var PHPDoc Block
At the top of your register.php file (right after the opening <?php tag and before any logic), add a docblock telling Intelephense exactly what $conn is:

```php
<?php
// Add this to avoid error intelephense(P1008)
/** @var mysqli $conn */
?>
```

- Common type examples

```
/** @var mysqli $conn */           // MySQLi connection object
/** @var PDO $pdo */               // PDO connection object
/** @var string $username */       // string
/** @var int $user_id */           // integer
/** @var float $price */           // float
/** @var bool $is_logged_in */     // boolean
/** @var array $rows */            // array
/** @var array<string, int> $counts */  // typed array (string keys → int values)
/** @var object $user */           // generic object
/** @var User $user */             // custom class
/** @var mysqli_result $result */  // MySQLi result set
/** @var callable $callback */     // a function
```

---

<a id="0005"></a>

## Fatal error to userfrendly alert

Using this method you can alert $error_no, $error_msg

```php
<?php
// Disable MySQLi exceptions
mysqli_report(MYSQLI_REPORT_OFF);
// Enable error reporting for development
error_reporting(E_ALL);
ini_set('display_errors', 1);

$sql = "UPDATE `diary` SET `date`='$date', `status`='$status', `category`='$category', `event`='$event' WHERE id = $id";
  $result = mysqli_query($conn, $sql);

  if ($result) {
    $msg = "Record updated successfully for ";
    header("Location: " . $base_url_diary . "/index.php?msg_type=Update&msg=" . $msg . urlencode($date) . " " . urlencode($event));
  } else {
    if (!mysqli_query($conn, $sql)) {
      $error_no = mysqli_errno($conn);
      $error_msg = mysqli_error($conn);
      $err = true;
    }
    $msg = "Record not be updated,. Error: " . $error_msg;
    header("Location: " . $base_url_diary . "/index.php?msg_type=Error&msg=" . urlencode($msg));
  }
?>
```

---

<a id="0006"></a>

## Error handling mysqli_error($conn)

```php
      // ---------------------- DS recomonded version mysqli_query() ------------------------
      if ($error === '') {
        $username_esc = mysqli_real_escape_string($conn, $username);

        if ($password !== '') {
          $hash_esc = mysqli_real_escape_string($conn, password_hash($password, PASSWORD_DEFAULT));
          $sql = "UPDATE `userss` SET `username`='$username_esc', `password_hash`='$hash_esc' WHERE id = $id";
        } else {
          $sql = "UPDATE `userss` SET `username`='$username_esc' WHERE id = $id";
        }

        if (mysqli_query($conn, $sql)) {
          header("Location: admin.php?alert_type=success&msg=" . urlencode("User updated successfully."));
          exit;
        } else {
          $error_msg = mysqli_error($conn);   // capture FIRST
          $error_no  = mysqli_errno($conn);
        $error_line = __LINE__;  // src code line
        $error_line = __LINE__ - 2;  // Adjust offset to point to the query line
          header("Location: " . $base_url_users . "/admin.php?alert_type=danger&msg=" . urlencode("Update failed: " . $error_msg));
          exit;
        }
      }
      // -------------- DS recomonded version Prepared statements version NOT WORK ----------
      if ($error === '') {
        // Decide which statement to prepare
        if ($password !== '') {
          $hash = password_hash($password, PASSWORD_DEFAULT);
          $sql = "UPDATE `userss` SET `username`=?, `password_hash`=? WHERE `id`=?";
        } else {
          $sql = "UPDATE `userss` SET `username`=? WHERE `id`=?";
        }

        // 1️⃣ Prepare
        $stmt = mysqli_prepare($conn, $sql);

        // 2️⃣ Guard: prepare failed (e.g. bad table name)
        if (!$stmt) {
          // Capture the message FIRST, then the code
          $error_msg = mysqli_error($conn);
          $error_no  = mysqli_errno($conn);

          $msg = "Record could not be updated. Error: " . $error_msg;
          header("Location: " . $base_url_users . "/admin.php?alert_type=danger&msg=" . urlencode($msg));
          exit;
        }

        // 3️⃣ Bind parameters
        if ($password !== '') {
          mysqli_stmt_bind_param($stmt, "ssi", $username, $hash, $id);
        } else {
          mysqli_stmt_bind_param($stmt, "si", $username, $id);
        }

        // 4️⃣ Execute
        if (mysqli_stmt_execute($stmt)) {
          $msg = "User updated successfully.";
          header("Location: admin.php?alert_type=success&msg=" . urlencode($msg));
          exit;
        }

        // 5️⃣ Execute failed — capture statement-level error
        $error_msg = mysqli_stmt_error($stmt);
        $error_no  = mysqli_stmt_errno($stmt);

        $msg = "Record could not be updated. Error: " . $error_msg;
        header("Location: " . $base_url_users . "/admin.php?alert_type=danger&msg=" . urlencode($msg));
        exit;
      }
```

---

---

<a id="0007"></a>
## Display All Session Variables (Loop)
``` php
<?php
session_start();
if (!empty($_SESSION)) {
    echo "<ul>";
    foreach ($_SESSION as $key => $value) {
        // If value is an array, convert it to a string
        if (is_array($value)) {
            $value = print_r($value, true);
        }
        echo "<li><strong>" . htmlspecialchars($key) . "</strong>: " 
             . htmlspecialchars($value) . "</li>";
    }
    echo "</ul>";
} else {
    echo "Session is empty.";
}
```
---

---

<a id="0008"></a>
---
## How to Download & Upgrade Office 2021 Free in Sinhala
[Video link](https://www.youtube.com/watch?v=Ogt1FCYmfZ4)

---

<a id="0009"></a>
## Use your laptop as a monitor
[Use a Laptop as a Monitor with HDMI](https://www.youtube.com/watch?v=f1RsqnbwhFs)
[How to Install OBS Studio in Windows 11](https://www.youtube.com/watch?v=IPUe3dZWAjo)
---

<a id="000#"></a>
---
## Next!!!!
---
