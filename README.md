# Maltimedia-Task
import tkinter as tk
from tkinter import messagebox
import json
import os

!apt-get update > /dev/null
!apt-get install -y xvfb > /dev/null 
!pip install pyvirtualdisplay > /dev/null

from pyvirtualdisplay import Display

TASKS_FILE = "tasks.json"

def load_tasks():
    """
    قراءة المهام من ملف JSON عند تشغيل البرنامج.
    يحتوي هذا الإصدار على معالجة محددة لخطأ JSON.
    """
    if not os.path.exists(TASKS_FILE):
        return []

    try:
        with open(TASKS_FILE, "r", encoding="utf-8") as f:
            data = json.load(f)

            if isinstance(data, list):
                return data
            return []
    except json.JSONDecodeError:
        messagebox.showwarning(
            "تحذير",
            f"تم العثور على ملف {TASKS_FILE} تالف، ستبدأ القائمة فارغة."
        )
        return []
    except Exception:
        
        return []


def save_tasks(tasks):
    """حفظ المهام في ملف JSON."""
    try:
        with open(TASKS_FILE, "w", encoding="utf-8") as f:
            json.dump(tasks, f, ensure_ascii=False, indent=4)
    except Exception as e:
        messagebox.showerror("خطأ", f"خطأ في حفظ المهام: {e}")


def add_task():
    task = entry_task.get().strip()
    if not task:
        messagebox.showwarning("تحذير", "اكتب مهمة قبل الضغط على Add")
        return

    listbox_tasks.insert(tk.END, task)
    entry_task.delete(0, tk.END)
    update_json_from_listbox()


def delete_selected_task():
    selected_indices = listbox_tasks.curselection()
    if not selected_indices:
        messagebox.showwarning("تحذير", "اختر مهمة لحذفها")
        return
    for index in reversed(selected_indices):
        listbox_tasks.delete(index)

    update_json_from_listbox()


def clear_all_tasks():
    if messagebox.askyesno("تأكيد", "هل أنت متأكد من مسح كل المهام؟"):
        listbox_tasks.delete(0, tk.END)
        update_json_from_listbox()


def update_json_from_listbox():
    """تحديث ملف JSON حسب المحتوى الحالي للـ Listbox."""
    tasks = list(listbox_tasks.get(0, tk.END))
    save_tasks(tasks)

with Display() as disp:
    root = tk.Tk()
    root.title("To-Do List - قائمة المهام")
    root.geometry("400x400")

   ة
    root.option_add('*Listbox.font', ('Arial', 12))
    root.option_add('*Entry.font', ('Arial', 12))
    root.option_add('*Listbox.direction', 'rtl')

    frame_top = tk.Frame(root)
    frame_top.pack(pady=10)

    entry_task = tk.Entry(frame_top, width=30)
    entry_task.pack(side=tk.LEFT, padx=5)

    btn_add = tk.Button(frame_top, text="إضافة (Add)", width=10, command=add_task)
    btn_add.pack(side=tk.LEFT)

   
    frame_list = tk.Frame(root)
    frame_list.pack(pady=10, fill=tk.BOTH, expand=True)

    scrollbar = tk.Scrollbar(frame_list)
    scrollbar.pack(side=tk.RIGHT, fill=tk.Y)

    listbox_tasks = tk.Listbox(
        frame_list,
        width=45,
        height=15,
        yscrollcommand=scrollbar.set,
        selectmode=tk.MULTIPLE 
    listbox_tasks.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)

    scrollbar.config(command=listbox_tasks.yview)

  
    frame_buttons = tk.Frame(root)
    frame_buttons.pack(pady=10)

    btn_delete = tk.Button(frame_buttons, text="حذف (Delete)", width=15, command=delete_selected_task)
    btn_delete.pack(side=tk.LEFT, padx=5)

    btn_clear = tk.Button(frame_buttons, text="مسح الكل (Clear All)", width=15, command=clear_all_tasks)
    btn_clear.pack(side=tk.LEFT, padx=5)

    for task in load_tasks():
        listbox_tasks.insert(tk.END, task)

    root.mainloop()
