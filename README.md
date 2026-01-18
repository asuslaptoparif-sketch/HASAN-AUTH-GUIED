# হাসান অথ (HasanAuth) - Advanced API Authentication System 🚀

এটি একটি শক্তিশালী API অথেন্টিকেশন সিস্টেম যা বিশেষভাবে C# এবং অন্যান্য প্ল্যাটফর্মের জন্য তৈরি করা হয়েছে। এই প্রোজেক্টে রয়েছে এডমিন ড্যাশবোর্ড, ইউজার ম্যানেজমেন্ট এবং সিকিউর SDK।

---

## 🇧🇩 হাসান অথ C# SDK গাইড (Bengali Guide)

এই গাইডে আমরা শিখবো কিভাবে **HasanAuth.cs** ব্যবহার করে আপনার C# উইন্ডোজ অ্যাপ্লিকেশনে (WinForms) লগইন সিস্টেম এবং ফর্ম ট্রানজিশন ব্যবহার করবেন।

### ১. প্রোজেক্ট সেটআপ (Project Setup)
প্রথমে আপনার Visual Studio প্রোজেক্টে নিচের ফাইলগুলো যোগ করুন:
1.  **HasanAuth.cs**: আপনার মূল SDK ফাইল।
2.  **Form1.cs**: লগইন ফর্ম।
3.  **Form2.cs**: লগইন হওয়ার পরের মেইন ফর্ম।

> [!IMPORTANT]
> প্রোজেক্টে অবশ্যই `System.Net.Http` রেফারেন্স যোগ করা থাকতে হবে।

---

### ২. হাসান অথ ব্যবহার করার নিয়ম (Usage)

#### ক. SDK ইনিশিয়ালাইজেশন (Handshake)
যেকোনো কাজ করার আগে অবশ্যই `Init()` কল করতে হবে। এটি সার্ভারের সাথে একটি সিকিউর কানেকশন তৈরি করে।

```csharp
public static HasanAuth auth = new HasanAuth(
    url: "http://your-server-ip:5000", 
    name: "আপনার অ্যাপের নাম", 
    ownerid: "আপনার আইডি", 
    ver: "1.0"
);

// Form Load এ এটি কল করুন
var res = await auth.Init();
```

#### খ. লগইন এবং ফর্ম পরিবর্তন (Login & Form Transition)
লগইন সফল হলে `Form1` হাইড করে `Form2` ওপেন করতে নিচের কোডটি ব্যবহার করুন:

```csharp
private async void btnLogin_Click(object sender, EventArgs e)
{
    var res = await auth.Login(txtUsername.Text, txtPassword.Text);
    
    if (res.success)
    {
        // লগইন সফল! Form2 তে যাচ্ছি
        Form2 main = new Form2();
        main.Show();
        this.Hide(); 
    }
    else
    {
        MessageBox.Show("ভুল ইউজারনেম বা পাসওয়ার্ড!");
    }
}
```

#### গ. ইউজারের তথ্য দেখা (User Info)
লগইন হওয়ার পর ইউজারের নাম বা সাবস্ক্রিপশন মেয়াদ দেখতে নিচের কোডটি ব্যবহার করুন:

```csharp
// ইউজারের নাম পেতে
string username = Form1.auth.info.username;

// সাবস্ক্রিপশন মেয়াদ পেতে
if (Form1.auth.info.subscriptions.Count > 0) {
    string expiry = Form1.auth.info.subscriptions[0].expiry;
}
```

---

### ৩. ফুল ওয়ার্কিং এক্সাম্পল (Full Example)

#### Form1 (Login Form) কোড:
````csharp
public partial class Form1 : Form
{
    private async void Form1_Load(object sender, EventArgs e)
    {
        await auth.Init(); // কানেকশন চেক
    }

    private async void btnLogin_Click(object sender, EventArgs e)
    {
        var res = await auth.Login(user, pass);
        if (res.success) {
            new Form2().Show();
            this.Hide();
        }
    }
}
````

#### Form2 (Main Dashboard) কোড:
````csharp
public partial class Form2 : Form
{
    public Form2()
    {
        InitializeComponent();
        this.Text = "Welcome " + Form1.auth.info.username;
    }
}
````

---

### কেন এই SDK সেরা?
✅ **Auto HWID**: ইউজার এক পিসি এর বেশি লগইন করতে পারবে না।
✅ **Handshake Security**: সার্ভারের সাথে সিকিউর সেশন তৈরি হয়।
✅ **Easy Transition**: ফর্ম ১ থেকে ফর্ম ২ এ যাওয়া খুবই সহজ।

এখনই আপনার প্রোজেক্টে ট্রাই করুন! কোনো সমস্যা হলে ড্যাশবোর্ড থেকে ক্রেডেন্সিয়াল চেক করুন।
