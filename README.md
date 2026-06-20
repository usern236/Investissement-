import random
from datetime import datetime, timedelta
from dataclasses import dataclass, field
from typing import List, Dict, Optional, Callable
from enum import Enum
import time
import json
import logging
import uuid
import tkinter as tk
from tkinter import messagebox
import tkinter.ttk as ttk

# Configuration du Logging
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s | %(levelname)-8s | %(name)s | %(message)s',
    handlers=[logging.StreamHandler()]
)
logger = logging.getLogger('GlobalPaymentAPI')

# --- ENUMS & DATA CLASSES INTERNATIONALES ---

class TransactionStatus(Enum):
    PENDING = "en_attente"
    OTP_REQUIRED = "otp_requis"
    VALIDATED = "validee"
    SUCCESS = "succes"
    FAILED = "echec"
    TIMEOUT = "delai_expire"
    CANCELLED = "annulee"

class PaymentMethod(Enum):
    ORANGE_MONEY = "Orange Money (Afrique)"
    MTN_MOMO = "MTN Mobile Money (Afrique)"
    MOOV_FLOOZ = "Moov Flooz (Afrique)"
    WAVE = "Wave (Afrique)"
    CREDIT_CARD = "Carte Bancaire (Visa/Mastercard - Europe/Monde)"
    PAYPAL = "PayPal (International)"

class Currency(Enum):
    XOF = "FCFA (XOF)"
    EUR = "Euro (€)"
    USD = "Dollar ($)"

@dataclass
class Investment:
    id: int
    name: str
    amount: float
    currency: Currency
    annual_return_pct: float
    start_date: datetime
    duration_months: int
    
    def current_value(self) -> float:
        months_elapsed = (datetime.now() - self.start_date).days / 30
        months_elapsed = max(0, min(months_elapsed, self.duration_months))
        return self.amount * (1 + (self.annual_return_pct / 100) * (months_elapsed / 12))
    
    def projected_value(self) -> float:
        return self.amount * (1 + (self.annual_return_pct / 100) * (self.duration_months / 12))

@dataclass
class GlobalTransaction:
    transaction_id: str
    method: PaymentMethod
    currency: Currency
    account_details: str  # Numéro de téléphone, Email ou N° de Carte
    amount: float
    status: TransactionStatus
    created_at: datetime
    otp_code: Optional[str] = None
    reference: str = field(default_factory=lambda: f"TXN-{random.randint(100000000, 999999999)}")
    fees: float = 0.0

# --- SIMULATEUR DE PASSERELLE INTERNATIONALE ---

class GlobalPaymentProcessor:
    """Processeur capable de traiter le Mobile Money, les Cartes et PayPal"""
    
    def __init__(self):
        logger.info("Passerelle de paiement internationale initialisée.")

    def process_initiation(self, method: PaymentMethod, currency: Currency, account: str, amount: float) -> GlobalTransaction:
        txn_id = f"PAY-{uuid.uuid4().hex[:8].upper()}"
        
        # Calcul des frais selon la méthode
        if method in [PaymentMethod.CREDIT_CARD, PaymentMethod.PAYPAL]:
            fees = round(amount * 0.034 + 0.25, 2) # Frais standards Stripe/PayPal (3.4% + 0.25)
        else:
            fees = round(amount * 0.01, 2) # Frais Mobile Money (1%)

        txn = GlobalTransaction(
            transaction_id=txn_id,
            method=method,
            currency=currency,
            account_details=account,
            amount=amount,
            status=TransactionStatus.PENDING,
            created_at=datetime.now(),
            fees=fees
        )

        # Logique de sécurisation selon la région
        if method in [PaymentMethod.ORANGE_MONEY, PaymentMethod.MTN_MOMO, PaymentMethod.MOOV_FLOOZ, PaymentMethod.WAVE]:
            txn.otp_code = f"{random.randint(100000, 999999)}"
            txn.status = TransactionStatus.OTP_REQUIRED
        elif method == PaymentMethod.CREDIT_CARD:
            txn.otp_code = f"{random.randint(100, 999)}" # Simule un code 3D Secure Européen
            txn.status = TransactionStatus.OTP_REQUIRED
        else:
            txn.status = TransactionStatus.SUCCESS # PayPal direct pour la simulation
            
        return txn

    def validate_payment(self, txn: GlobalTransaction, code: str) -> bool:
        if txn.status == TransactionStatus.OTP_REQUIRED and code == txn.otp_code:
            txn.status = TransactionStatus.SUCCESS
            return True
        elif txn.status == TransactionStatus.SUCCESS:
            return True
        txn.status = TransactionStatus.FAILED
        return False

# --- INTERFACE GRAPHIQUE HAUT DE GAMME (TKINTER MODERNISÉ) ---

class PremiumApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Premium Global Investment & Payment Portal")
        self.root.geometry("750x600")
        self.root.configure(bg="#0F172A") # Fond Sombre Ardoise (Ultra moderne Luxe)
        
        self.processor = GlobalPaymentProcessor()
        self.current_txn = None
        
        self._setup_styles()
        self._create_widgets()

    def _setup_styles(self):
        style = ttk.Style()
        style.theme_use('clam')
        style.configure('TLabel', background='#0F172A', foreground='#F8FAFC', font=('Helvetica', 11))
        style.configure('Header.TLabel', font=('Helvetica', 18, 'bold'), foreground='#38BDF8')
        style.configure('Card.TFrame', background='#1E293B', relief='flat')

    def _create_widgets(self):
        # Titre Principal
        title = ttk.Label(self.root, text="PORTAIL D'INVESTISSEMENT INTERNATIONAL", style="Header.TLabel")
        title.pack(pady=25)

        # Conteneur Principal (Card Layout)
        main_frame = tk.Frame(self.root, bg='#1E293B', bd=0, highlightbackground="#334155", highlightthickness=1)
        main_frame.pack(padx=30, pady=10, fill='both', expand=True)

        # Champs de saisie
        ttk.Label(main_frame, text="Montant de l'investissement :", background='#1E293B').grid(row=0, column=0, padx=20, pady=15, sticky='w')
        self.amount_entry = tk.Entry(main_frame, bg='#0F172A', fg='#F8FAFC', insertbackground='white', bd=0, font=('Helvetica', 12))
        self.amount_entry.grid(row=0, column=1, padx=20, pady=15, width=25)
        self.amount_entry.insert(0, "1000")

        ttk.Label(main_frame, text="Devise :", background='#1E293B').grid(row=1, column=0, padx=20, pady=15, sticky='w')
        self.currency_combo = ttk.Combobox(main_frame, values=[c.value for c in Currency], state="readonly")
        self.currency_combo.grid(row=1, column=1, padx=20, pady=15, width=23)
        self.currency_combo.current(1) # Euro par défaut

        ttk.Label(main_frame, text="Méthode de paiement :", background='#1E293B').grid(row=2, column=0, padx=20, pady=15, sticky='w')
        self.method_combo = ttk.Combobox(main_frame, values=[m.value for m in PaymentMethod], state="readonly")
        self.method_combo.grid(row=2, column=1, padx=20, pady=15, width=23)
        self.method_combo.current(4) # Carte bancaire par défaut

        ttk.Label(main_frame, text="Coordonnées de paiement (N° Compte / Email / Carte) :", background='#1E293B').grid(row=3, column=0, padx=20, pady=15, sticky='w')
        self.account_entry = tk.Entry(main_frame, bg='#0F172A', fg='#F8FAFC', insertbackground='white', bd=0, font=('Helvetica', 12))
        self.account_entry.grid(row=3, column=1, padx=20, pady=15, width=25)
        self.account_entry.insert(0, "user@domain.com")

        # Bouton Action Principal (Style Haut de gamme)
        self.btn_pay = tk.Button(main_frame, text="Initier le Paiement Sécurisé", bg="#0EA5E9", fg="white", 
                                 font=('Helvetica', 12, 'bold'), activebackground="#0284C7", activeforeground="white",
                                 bd=0, cursor="hand2", command=self._handle_initiation)
        self.btn_pay.grid(row=4, column=0, columnspan=2, pady=25, padx=20, fill='x')

        # Zone d'affichage des statuts et OTP
        self.status_frame = tk.Frame(main_frame, bg='#334155', height=100)
        self.status_frame.grid(row=5, column=0, columnspan=2, padx=20, pady=10, fill='x')
        
        self.status_label = tk.Label(self.status_frame, text="En attente d'une action...", bg='#334155', fg='#94A3B8', font=('Helvetica', 10, 'italic'))
        self.status_label.pack(pady=10)

    def _handle_initiation(self):
        try:
            amount = float(self.amount_entry.get())
            curr_val = self.currency_combo.get()
            meth_val = self.method_combo.get()
            account = self.account_entry.get()

            currency = [c for c in Currency if c.value == curr_val][0]
            method = [m for m in PaymentMethod if m.value == meth_val][0]

            self.current_txn = self.processor.process_initiation(method, currency, account, amount)

            if self.current_txn.status == TransactionStatus.OTP_REQUIRED:
                # Création d'une fenêtre popup élégante pour l'authentification (3D Secure ou OTP SMS)
                self._prompt_otp()
            else:
                self.status_label.config(text=f"✅ Succès ! ID: {self.current_txn.transaction_id} | Frais inclus : {self.current_txn.fees} {currency.name}", fg="#10B981")
                messagebox.showinfo("Paiement Réussi", f"Votre investissement de {amount} {currency.name} a été validé à l'international !")

        except ValueError:
            messagebox.showerror("Erreur de Saisie", "Veuillez entrer un montant numérique valide.")

    def _prompt_otp(self):
        otp_win = tk.Toplevel(self.root)
        otp_win.title("🔒 Vérification Sécurisée")
        otp_win.geometry("380x200")
        otp_win.configure(bg="#1E293B")
        otp_win.transient(self.root)
        otp_win.grab_set()

        # Notification de simulation du code envoyé
        simulated_code = self.current_txn.otp_code
        logger.info(f"[SIMULATION SÉCURITÉ] Code envoyé à l'utilisateur : {simulated_code}")

        tk.Label(otp_win, text=f"Entrez le code de vérification reçu \n(Code simulé dans votre terminal : {simulated_code})", 
                 bg="#1E293B", fg="#F8FAFC", font=('Helvetica', 10)).pack(pady=15)
        
        otp_entry = tk.Entry(otp_win, bg='#0F172A', fg='#F8FAFC', insertbackground='white', bd=0, font=('Helvetica', 14), justify='center')
        otp_entry.pack(pady=10, width=15)

        def verify():
            code = otp_entry.get()
            success = self.processor.validate_payment(self.current_txn, code)
            if success:
                self.status_label.config(text=f"✅ Validé avec succès à l'international ! (Frais de transfert: {self.current_txn.fees})", fg="#10B981")
                messagebox.showinfo("Succès", "Authentification réussie. Fonds transférés.")
                otp_win.destroy()
            else:
                messagebox.showerror("Échec", "Code incorrect. Transaction avortée.")
                self.status_label.config(text="❌ Échec de l'authentification.", fg="#EF4444")
                otp_win.destroy()

        tk.Button(otp_win, text="Confirmer l'opération", bg="#10B981", fg="white", bd=0, font=('Helvetica', 11, 'bold'),
                  command=verify, cursor="hand2").pack(pady=15, fill='x', padx=30)

if __name__ == "__main__":
    root = tk.Tk()
    app = PremiumApp(root)
    root.mainloop()
