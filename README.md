# Investissement-
Code source de site créé avec v0.dev

import random
from datetime import datetime, timedelta
from dataclasses import dataclass, field
from typing import List, Dict, Optional, Callable
from enum import Enum
import time
import json
import logging
import uuid

logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s | %(levelname)-8s | %(name)s | %(message)s',
    handlers=[
        logging.StreamHandler(),
        logging.FileHandler('mobile_money_debug.log', mode='w')
    ]
)
logger = logging.getLogger('MobileMoneyAPI')
api_logger = logging.getLogger('APIGateway')
invest_logger = logging.getLogger('InvestApp')

class TransactionStatus(Enum):
    PENDING = "en_attente"
    OTP_REQUIRED = "otp_requis"
    VALIDATED = "validee"
    SUCCESS = "succes"
    FAILED = "echec"
    TIMEOUT = "delai_expire"
    CANCELLED = "annulee"

class MobileMoneyOperator(Enum):
    ORANGE_MONEY = "Orange Money"
    MTN_MOMO = "MTN Mobile Money"
    MOOV_FLOOZ = "Moov Flooz"
    WAVE = "Wave"

@dataclass
class Investment:
    id: int
    name: str
    type: str
    amount: float
    annual_return_pct: float
    start_date: datetime
    duration_months: int
    
    def current_value(self) -> float:
        months_elapsed = (datetime.now() - self.start_date).days / 30
        months_elapsed = max(0, min(months_elapsed, self.duration_months))
        return self.amount * (1 + (self.annual_return_pct / 100) * (months_elapsed / 12))
    
    def projected_value(self) -> float:
        return self.amount * (1 + (self.annual_return_pct / 100) * (self.duration_months / 12))
    
    def profit(self) -> float:
        return self.projected_value() - self.amount

@dataclass
class APIRequestLog:
    request_id: str
    timestamp: datetime
    method: str
    endpoint: str
    headers: Dict
    payload: Dict
    response_status: Optional[str] = None
    response_body: Optional[Dict] = None
    latency_ms: Optional[float] = None
    
    def to_dict(self):
        return {
            "request_id": self.request_id,
            "timestamp": self.timestamp.isoformat(),
            "method": self.method,
            "endpoint": self.endpoint,
            "latency_ms": self.latency_ms,
            "status": self.response_status
        }

@dataclass
class MobileMoneyTransaction:
    transaction_id: str
    operator: MobileMoneyOperator
    phone_number: str
    amount: float
    description: str
    status: TransactionStatus
    created_at: datetime
    otp_code: Optional[str] = None
    validated_at: Optional[datetime] = None
    reference: str = field(default_factory=lambda: f"TXN-{random.randint(100000000, 999999999)}")
    api_response: Dict = field(default_factory=dict)
    retry_count: int = 0
    api_logs: List[APIRequestLog] = field(default_factory=list)
    
    def add_api_log(self, log: APIRequestLog):
        self.api_logs.append(log)
        logger.debug(f"[TXN:{self.transaction_id}] API call logged: {log.request_id}")

class APIGatewaySimulator:
    def __init__(self, operator: MobileMoneyOperator):
        self.operator = operator
        self.request_history: List[Dict] = []
        self.endpoint_configs = self._load_endpoint_config()
        logger.debug(f"APIGateway initialized for {operator.value}")
        
    def _load_endpoint_config(self) -> Dict:
        configs = {
            MobileMoneyOperator.ORANGE_MONEY: {
                "base_url": "https://api.orange-money.com/v2",
                "auth_type": "OAuth2",
                "endpoints": {
                    "initiate": "/payments/initiate",
                    "validate": "/payments/validate",
                    "status": "/payments/status",
                    "balance": "/accounts/balance"
                },
                "headers": {
                    "X-API-Version": "2.1",
                    "X-Merchant-ID": "INVST_APP_001"
                }
            },
            MobileMoneyOperator.MTN_MOMO: {
                "base_url": "https://api.mtn-momo.com/collection",
                "auth_type": "ApiKey-Basic",
                "endpoints": {
                    "initiate": "/v1_0/requesttopay",
                    "validate": "/v1_0/validate",
                    "status": "/v1_0/requesttopay/{referenceId}",
                    "balance": "/v1_0/account/balance"
                },
                "headers": {
                    "Ocp-Apim-Subscription-Key": "sub-key-placeholder",
                    "X-Target-Environment": "production"
                }
            },
            MobileMoneyOperator.MOOV_FLOOZ: {
                "base_url": "https://api.moov-africa.com/flooz",
                "auth_type": "HMAC-SHA256",
                "endpoints": {
                    "initiate": "/api/payment",
                    "validate": "/api/validate",
                    "status": "/api/status",
                    "balance": "/api/balance"
                }
            },
            MobileMoneyOperator.WAVE: {
                "base_url": "https://api.wave.com/v3",
                "auth_type": "Bearer-JWT",
                "endpoints": {
                    "initiate": "/checkouts",
                    "validate": "/checkouts/validate",
                    "status": "/checkouts/{id}",
                    "balance": "/wallets/balance"
                }
            }
        }
        return configs.get(operator, configs[MobileMoneyOperator.ORANGE_MONEY])
    
    def simulate_http_request(
        self,
        method: str,
        endpoint: str,
        payload: Dict,
        auth_token: Optional[str] = None
    ) -> APIRequestLog:
        request_id = str(uuid.uuid4())[:8].upper()
        start_time = time.time()
        
        logger.debug(f"[REQ:{request_id}] {method} {self.endpoint_configs['base_url']}{endpoint}")
        logger.debug(f"[REQ:{request_id}] Payload: {json.dumps(payload, indent=2)}")
        
        headers = self.endpoint_configs.get("headers", {}).copy()
        if auth_token:
            auth_header = self._get_auth_header(auth_token)
            headers.update(auth_header)
        
        logger.debug(f"[REQ:{request_id}] Headers: {json.dumps(headers, indent=2)}")
        
        network_latency = random.uniform(150, 800)
        processing_delay = random.uniform(50, 300)
        total_delay = (network_latency + processing_delay) / 1000
        
        time.sleep(total_delay * 0.2)
        
        response_status, response_body = self._generate_simulated_response(
            method, endpoint, payload
        )
        
        elapsed_ms = (time.time() - start_time) * 1000
        
        logger.debug(f"[REQ:{request_id}] Response {response_status} in {elapsed_ms:.1f}ms")
        logger.debug(f"[REQ:{request_id}] Body: {json.dumps(response_body, indent=2) if isinstance(response_body, dict) else response_body}")
        
        log = APIRequestLog(
            request_id=request_id,
            timestamp=datetime.now(),
            method=method,
            endpoint=f"{self.endpoint_configs['base_url']}{endpoint}",
            headers=headers,
            payload=payload,
            response_status=response_status,
            response_body=response_body,
            latency_ms=round(elapsed_ms, 2)
        )
        
        self.request_history.append(log.to_dict())
        return log
    
    def _get_auth_header(self, token: str) -> Dict:
        auth_type = self.endpoint_configs.get("auth_type", "Bearer")
        if auth_type == "OAuth2":
            return {"Authorization": f"Bearer {token}"}
        elif auth_type == "ApiKey-Basic":
            return {
                "Authorization": f"Basic {token}",
                "X-User-ID": "invest_app_user"
            }
        elif auth_type == "HMAC-SHA256":
            timestamp = int(time.time())
            signature = self._generate_hmac_signature(token, timestamp)
            return {
                "X-Timestamp": str(timestamp),
                "X-Signature": signature
            }
        return {"Authorization": f"Bearer {token}"}
    
    def _generate_hmac_signature(self, secret: str, timestamp: int) -> str:
        data = f"{secret}:{timestamp}:invest_app"
        return hash(str(data)) % 1000000
    
    def _generate_simulated_response(self, method: str, endpoint: str, payload: Dict):
        if "/initiate" in endpoint or "/requesttopay" in endpoint:
            return "202 Accepted", {
                "status": "pending",
                "session_id": f"SES-{random.randint(10000, 99999)}",
                "expires_in": 180,
                "notification_channel": "SMS",
                "gateway_reference": f"GW-{uuid.uuid4().hex[:12].upper()}"
            }
        elif "/validate" in endpoint:
            if random.random() < 0.05:
                return "422 Unprocessable", {
                    "error_code": "INVALID_OTP",
                    "message": "Code OTP incorrect"
                }
            return "200 OK", {
                "status": "validated",
                "validation_id": f"VAL-{random.randint(1000, 9999)}"
            }
        elif "/status" in endpoint:
            statuses = ["pending", "successful", "failed"]
            return "200 OK", {
                "transaction_status": random.choice(statuses),
                "financial_transaction_id": f"FT-{random.randint(100000000, 999999999)}"
            }
        elif "/balance" in endpoint:
            return "200 OK", {
                "available_balance": round(random.uniform(5000, 1000000), 2),
                "currency": "XOF",
                "ledger_balance": round(random.uniform(5000, 1000000), 2)
            }
        return "200 OK", {"status": "ok"}
    
    def get_request_stats(self) -> Dict:
        if not self.request_history:
            return {"total_requests": 0}
        total = len(self.request_history)
        avg_latency = sum(r.get("latency_ms", 0) for r in self.request_history) / total
        success_rate = sum(1 for r in self.request_history if "OK" in str(r.get("status", ""))) / total
        return {
            "total_requests": total,
            "avg_latency_ms": round(avg_latency, 2),
            "success_rate_pct": round(success_rate * 100, 1),
            "operator": self.operator.value
        }

class MobileMoneyAPI:
    def __init__(self, operator: MobileMoneyOperator, api_key: str = "simulation_key"):
        self.operator = operator
        self.api_key = api_key
        self.base_url = self._get_api_url()
        self.timeout_seconds = 120
        self.max_retries = 3
        self.gateway = APIGatewaySimulator(operator)
        self.auth_token = self._authenticate()
        logger.info(f"MobileMoneyAPI initialized for {operator.value}")
        logger.debug(f"Auth token obtained: {self.auth_token[:20]}...")
        
    def _authenticate(self) -> str:
        logger.debug(f"Authenticating with {self.operator.value}...")
        auth_payload = {
            "client_id": f"invest_app_{self.operator.name.lower()}",
            "client_secret": f"sec_{random.randint(10000, 99999)}",
            "grant_type": "client_credentials"
        }
        log = self.gateway.simulate_http_request("POST", "/auth/token", auth_payload)
        mock_token = f"tok_{uuid.uuid4().hex}"
        logger.debug(f"Authentication successful, token received")
        return mock_token
        
    def _get_api_url(self) -> str:
        return self.gateway.endpoint_configs["base_url"]
    
    def _simulate_network_delay(self):
        delay = random.uniform(0.5, 2.5)
        logger.debug(f"Network delay simulation: {delay:.2f}s")
        time.sleep(delay)
    
    def _get_endpoint(self, operation: str) -> str:
        return self.gateway.endpoint_configs["endpoints"].get(operation, "/default")
    
    def initiate_payment(self, phone_number: str, amount: float, description: str) -> MobileMoneyTransaction:
        logger.info(f"Initiating payment: {amount} FCFA to {phone_number}")
        api_logger.info(f"PAYMENT_INIT | {self.operator.value} | {amount} | {phone_number}")
        
        self._simulate_network_delay()
        
        transaction_id = f"MM-{self.operator.value[:3].upper()}-{random.randint(100000, 999999)}"
        logger.debug(f"Generated transaction ID: {transaction_id}")
        
        if not self._validate_phone_number(phone_number):
            logger.warning(f"Invalid phone number format: {phone_number}")
            api_logger.error(f"PAYMENT_INIT_FAILED | invalid_phone | {phone_number}")
            return MobileMoneyTransaction(
                transaction_id=transaction_id,
                operator=self.operator,
                phone_number=phone_number,
                amount=amount,
                description=description,
                status=TransactionStatus.FAILED,
                created_at=datetime.now(),
                api_response={"error": "numero_invalide", "message": "Format de numéro incorrect"}
            )
        
        api_payload = {
            "amount": amount,
            "currency": "XOF",
            "external_id": transaction_id,
            "payer": {
                "party_id_type": "MSISDN",
                "party_id": phone_number
            },
            "payer_message": description[:50],
            "payee_note": f"InvestApp Payment {datetime.now().strftime('%Y%m%d')}"
        }
        
        endpoint = self._get_endpoint("initiate")
        api_log = self.gateway.simulate_http_request("POST", endpoint, api_payload, self.auth_token)
        
        if random.random() < 0.05:
            logger.error("Simulated network/service failure")
            api_logger.error(f"PAYMENT_INIT_FAILED | network_error | {transaction_id}")
            txn = MobileMoneyTransaction(
                transaction_id=transaction_id,
                operator=self.operator,
                phone_number=phone_number,
                amount=amount,
                description=description,
                status=TransactionStatus.FAILED,
                created_at=datetime.now(),
                api_response={"error": "reseau_indisponible", "message": "Service temporairement indisponible"}
            )
            txn.add_api_log(api_log)
            return txn
        
        otp_code = f"{random.randint(100000, 999999)}"
        logger.debug(f"Generated OTP: {otp_code} for transaction {transaction_id}")
        
        api_response = {
            "status": "pending_validation",
            "message": f"Vous allez recevoir un code OTP sur {phone_number}",
            "session_id": f"SES-{random.randint(10000, 99999)}",
            "expires_in": 180,
            "gateway_response": api_log.response_body
        }
        
        if self.operator == MobileMoneyOperator.ORANGE_MONEY:
            api_response["notification_sent"] = "SMS"
            api_response["push_notification"] = True
            api_response["orange_specific"] = {"channel": "NOTIFICATION_CENTER"}
        elif self.operator == MobileMoneyOperator.MTN_MOMO:
            api_response["notification_sent"] = "USSD_POPUP"
            api_response["ussd_code"] = "*126#"
            api_response["mtn_specific"] = {"menu_option": "1"}
        
        txn = MobileMoneyTransaction(
            transaction_id=transaction_id,
            operator=self.operator,
            phone_number=phone_number,
            amount=amount,
            description=description,
            status=TransactionStatus.OTP_REQUIRED,
            created_at=datetime.now(),
            otp_code=otp_code,
            api_response=api_response
        )
        txn.add_api_log(api_log)
        logger.info(f"Payment initiated successfully: {transaction_id}, awaiting OTP")
        return txn
    
    def validate_otp(self, transaction: MobileMoneyTransaction, user_otp: str) -> MobileMoneyTransaction:
        logger.info(f"Validating OTP for transaction {transaction.transaction_id}")
        api_logger.info(f"OTP_VALIDATE | {transaction.transaction_id} | attempt {transaction.retry_count + 1}")
        
        self._simulate_network_delay()
        
        elapsed = (datetime.now() - transaction.created_at).total_seconds()
        if elapsed > self.timeout_seconds:
            logger.warning(f"Transaction timeout after {elapsed:.0f}s")
            transaction.status = TransactionStatus.TIMEOUT
            transaction.api_response["error"] = "delai_expire"
            return transaction
        
        api_payload = {
            "session_id": transaction.api_response.get("session_id"),
            "otp": user_otp,
            "transaction_id": transaction.transaction_id
        }
        
        endpoint = self._get_endpoint("validate")
        api_log = self.gateway.simulate_http_request("POST", endpoint, api_payload, self.auth_token)
        transaction.add_api_log(api_log)
        
        if user_otp == "000000":
            logger.info(f"User cancelled transaction {transaction.transaction_id} with code 000000")
            transaction.status = TransactionStatus.CANCELLED
            transaction.api_response = {
                "error": "validation_annulee",
                "message": "Transaction annulée par l'utilisateur (code 000000)"
            }
            return transaction
        
        if user_otp != transaction.otp_code:
            transaction.retry_count += 1
            logger.warning(f"Invalid OTP attempt {transaction.retry_count}/3 for {transaction.transaction_id}")
            if transaction.retry_count >= 3:
                logger.error(f"Max retry exceeded, failing transaction {transaction.transaction_id}")
                transaction.status = TransactionStatus.FAILED
                transaction.api_response = {
                    "error": "tentatives_echouees",
                    "message": "Trop de tentatives échouées, transaction annulée"
                }
            else:
                transaction.api_response = {
                    "error": "otp_invalide",
                    "message": f"Code incorrect, {3 - transaction.retry_count} tentatives restantes",
                    "remaining_attempts": 3 - transaction.retry_count
                }
            return transaction
        
        api_payload_confirm = {
            "transaction_id": transaction.transaction_id,
            "confirmation_code": f"CONF-{random.randint(1000, 9999)}"
        }
        confirm_log = self.gateway.simulate_http_request(
            "POST", "/payments/confirm", api_payload_confirm, self.auth_token
        )
        transaction.add_api_log(confirm_log)
        
        if random.random() < 0.03:
            logger.warning(f"Insufficient balance simulation for {transaction.transaction_id}")
            transaction.status = TransactionStatus.FAILED
            transaction.api_response = {
                "error": "solde_insuffisant",
                "message": "Solde insuffisant pour effectuer cette transaction",
                "gateway_error": confirm_log.response_body
            }
            return transaction
        
        transaction.status = TransactionStatus.VALIDATED
        transaction.validated_at = datetime.now()
        transaction.api_response = {
            "status": "validated",
            "message": "Transaction validée avec succès",
            "processing_status": "en_cours",
            "validation_api_response": confirm_log.response_body
        }
        logger.info(f"Transaction {transaction.transaction_id} validated, finalizing...")
        
        self._simulate_network_delay()
        
        if random.random() < 0.02:
            logger.error(f"Finalization failure simulation for {transaction.transaction_id}")
            transaction.status = TransactionStatus.FAILED
            transaction.api_response = {
                "error": "echec_finalisation",
                "message": "Erreur lors de la finalisation, fonds non débités"
            }
            return transaction
        
        final_payload = {"transaction_id": transaction.transaction_id, "finalize": True}
        final_log = self.gateway.simulate_http_request(
            "POST", "/payments/finalize", final_payload, self.auth_token
        )
        transaction.add_api_log(final_log)
        
        transaction.status = TransactionStatus.SUCCESS
        transaction.api_response.update({
            "status": "completed",
            "message": "Transaction complétée avec succès",
            "balance_after": round(random.uniform(0, 500000), 2),
            "fees": round(transaction.amount * 0.01, 2) if transaction.amount > 10000 else 0,
            "transaction_receipt": f"RCPT-{random.randint(1000000000, 9999999999)}",
            "finalization_response": final_log.response_body
        })
        logger.info(f"Transaction {transaction.transaction_id} completed successfully")
        
        return transaction
    
    def check_balance(self, phone_number: str) -> Dict:
        logger.debug(f"Checking balance for {phone_number}")
        endpoint = self._get_endpoint("balance")
        
        api_payload = {"account_msisdn": phone_number}
        api_log = self.gateway.simulate_http_request("GET", endpoint, api_payload, self.auth_token)
        
        self._simulate_network_delay()
        result = {
            "phone_number": phone_number,
            "balance": api_log.response_body.get("available_balance", round(random.uniform(5000, 1000000), 2)),
            "currency": "XOF",
            "last_updated": datetime.now().isoformat(),
            "api_request_id": api_log.request_id
        }
        logger.debug(f"Balance retrieved: {result['balance']} {result['currency']}")
        return result
    
    def get_transaction_status(self, transaction_id: str) -> Dict:
        logger.debug(f"Querying status for {transaction_id}")
        endpoint = self._get_endpoint("status").format(referenceId=transaction_id)
        
        api_payload = {"transaction_id": transaction_id}
        api_log = self.gateway.simulate_http_request("GET", endpoint, api_payload, self.auth_token)
        
        self._simulate_network_delay()
        return {
            "transaction_id": transaction_id,
            "status": api_log.response_body.get("transaction_status", random.choice([s.value for s in TransactionStatus])),
            "timestamp": datetime.now().isoformat(),
            "api_request_id": api_log.request_id
        }
    
    def _validate_phone_number(self, phone_number: str) -> bool:
        prefixes = {
            MobileMoneyOperator.ORANGE_MONEY: ["+22507", "07", "0022507"],
            MobileMoneyOperator.MTN_MOMO: ["+22505", "05", "0022505"],
            MobileMoneyOperator.MOOV_FLOOZ: ["+22501", "01", "0022501"],
            MobileMoneyOperator
